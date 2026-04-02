# husar/ui — CLI Style System Design Document

## Purpose

A shared Go library providing a coherent, professional terminal output system for all husar CLI applications (audio controller, display controller, audio amplifier, presence detector, provisioner, and future tools). The library unifies step tracking, progress indication, result reporting, and structured logging under a single visual language and API.

## Goals

- **Consistent look** across all husar CLI tools — same colors, icons, spacing, and output structure.
- **Single dependency** for all output concerns — no mixing of ad-hoc `fmt.Println`, random spinner libraries, and disparate logging calls.
- **slog-native** — the entire system is driven through `log/slog` interfaces where possible, so existing code and libraries that use `slog` integrate without changes.
- **Graceful degradation** — beautiful in a modern terminal, clean and parseable when piped, machine-readable with `--json`.
- **Agent-implementable** — interfaces are small, types are concrete, and behavior is fully specified.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    Your CLI App                          │
│   (husar-audio, provisioner, gateway-discover, ...)     │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                    husar/ui API                          │
│                                                         │
│  ┌────────────┐ ┌────────────┐ ┌──────────┐ ┌────────┐ │
│  │   Steps    │ │  Progress  │ │ Results  │ │  slog   │ │
│  │ ordered /  │ │ spinner /  │ │ ✓ ✗ ⚠ ◌  │ │handler │ │
│  │ unordered  │ │   bar      │ │          │ │        │ │
│  └─────┬──────┘ └─────┬──────┘ └────┬─────┘ └───┬────┘ │
│        └──────────────┼─────────────┘            │      │
│                       ▼                          │      │
│              ┌────────────────┐                  │      │
│              │    Renderer    │◄─────────────────┘      │
│              │ (owns stderr,  │                          │
│              │  serializes    │                          │
│              │  all writes)   │                          │
│              └───────┬────────┘                          │
│                      ▼                                   │
│              ┌────────────────┐                          │
│              │     Theme      │                          │
│              │ palette, icons,│                          │
│              │ profile detect │                          │
│              └────────────────┘                          │
└─────────────────────────────────────────────────────────┘
                         │
                         ▼
              ┌────────────────────┐
              │  lipgloss v2       │
              │  charmbracelet/log │
              │  colorprofile      │
              │  x/term            │
              └────────────────────┘
```

---

## Dependencies

| Package | Purpose | Notes |
|---|---|---|
| `charm.land/lipgloss/v2` | Styling, color, layout | Pure styles, no I/O ownership |
| `charm.land/log/v2` | slog.Handler foundation | Custom levels, formatters, lipgloss integration |
| `github.com/charmbracelet/colorprofile` | Terminal color capability detection | Used by lipgloss v2 internally, also exposed for theme |
| `golang.org/x/term` | Terminal width detection, raw mode check | Lightweight, no CGo |

**Explicitly excluded:**

- `bubbletea` — we are building non-interactive CLIs, not TUIs. Bubble Tea requires an event loop and owns stdin/stdout, which conflicts with tools that run a sequence of operations and exit.
- `bubbles/spinner` — requires Bubble Tea. We implement our own goroutine-based spinner (~50 lines) for full control over output coordination.
- `briandowns/spinner` — standalone but uses its own color system (fatih/color), doesn't integrate with lipgloss themes.
- `schollz/progressbar` — good standalone bar but its own styling system; doesn't compose with our theme.

---

## Component Specifications

### 1. Theme

The Theme is the single source of truth for visual identity. Every other component reads from it.

```go
package ui

type Theme struct {
    // Color palette (lipgloss colors, auto-downsampled by colorprofile)
    Primary     lipgloss.Color // accent for active elements (e.g., "#7C3AED")
    Success     lipgloss.Color // step completed (e.g., "#10B981")
    Danger      lipgloss.Color // step failed (e.g., "#EF4444")
    Warning     lipgloss.Color // step warning (e.g., "#F59E0B")
    Muted       lipgloss.Color // skipped, secondary info (e.g., "#6B7280")
    Info        lipgloss.Color // informational (e.g., "#3B82F6")

    // Icons (single-rune or short strings)
    IconPending   string // "○" — step not yet started
    IconRunning   string // animated, handled by spinner charset
    IconSuccess   string // "✓"
    IconFail      string // "✗"
    IconWarning   string // "⚠"
    IconSkipped   string // "◌"
    IconInfo      string // "●"
    IconBullet    string // "•" — unordered step marker

    // Spinner charset (Braille dots recommended)
    SpinnerFrames []string // {"⠋","⠙","⠹","⠸","⠼","⠴","⠦","⠧","⠇","⠏"}
    SpinnerFPS    time.Duration // 80ms recommended

    // Layout
    PrefixWidth   int  // fixed-width prefix column for alignment (e.g., 12)

    // Behavior
    Profile       colorprofile.Profile // detected at init, or forced
    IsTTY         bool                 // true if stderr is a terminal
    TermWidth     int                  // terminal width in columns, 80 fallback
}
```

**Initialization:**

```go
func DefaultTheme() *Theme          // detects profile, TTY, width automatically
func PlainTheme() *Theme            // no color, ASCII icons, for non-TTY
func (t *Theme) ForceProfile(p colorprofile.Profile) // override detection
```

The default theme detects the terminal at construction time using `colorprofile.Detect(os.Stderr, os.Environ())` and `term.IsTerminal(int(os.Stderr.Fd()))`. Non-TTY detection automatically switches to `PlainTheme`.

**Customization pattern:**

```go
theme := ui.DefaultTheme()
theme.Primary = lipgloss.Color("#6D28D9") // override just what you need
```

---

### 2. Renderer

The Renderer owns `os.Stderr` and serializes all writes. It solves the core problem of spinner + log output coexistence.

```go
type Renderer struct {
    mu         sync.Mutex
    w          io.Writer       // os.Stderr
    theme      *Theme
    activeLine *activeLine     // currently displayed spinner line, nil if none
}
```

**Behavior:**

- `PrintLine(line string)` — if a spinner is active, clears the spinner line (`\r` + clear-to-EOL), prints the new line with `\n`, then redraws the spinner line. If no spinner, just prints with `\n`.
- `SetActiveLine(line string)` — writes the line with `\r` (no newline), making it the current overwritable line. Used by the spinner.
- `ClearActiveLine()` — clears the current spinner line. Used when a step completes.
- All methods acquire the mutex. This is the **only** code path that writes to stderr.

**Non-TTY mode:** `SetActiveLine` and `ClearActiveLine` are no-ops. The spinner is disabled entirely. `PrintLine` writes lines normally. This means in piped mode, you get clean line-by-line output with no ANSI cursor manipulation.

---

### 3. Step Tracker

The primary API for application code. Manages a sequence of operations with lifecycle tracking.

#### 3.1 Types

```go
type StepStatus int

const (
    StatusPending StepStatus = iota
    StatusRunning
    StatusSuccess
    StatusFail
    StatusWarning
    StatusSkipped
)

type StepStyle int

const (
    Unordered StepStyle = iota // bullet prefix: "•"
    Ordered                    // numbered prefix: "[3/7]"
)

type Step struct {
    tracker    *Tracker
    index      int        // 0-based position
    total      int        // total steps (0 = unordered, unknown)
    message    string     // main step description
    detail     string     // optional sub-status (e.g., "resolving DNS")
    status     StepStatus
    startedAt  time.Time
    finishedAt time.Time
    logBuffer  []logEntry // buffered verbose logs for this step
}
```

#### 3.2 Tracker API

```go
type Tracker struct {
    renderer  *Renderer
    theme     *Theme
    steps     []*Step
    current   *Step       // currently active step (has spinner)
    style     StepStyle
    total     int         // 0 = dynamic/unknown
    verbose   bool
}

// Construction
func NewTracker(theme *Theme, opts ...TrackerOption) *Tracker

type TrackerOption func(*Tracker)
func WithStyle(s StepStyle) TrackerOption
func WithTotal(n int) TrackerOption        // enables ordered mode, sets total
func WithVerbose(v bool) TrackerOption
func WithWriter(w io.Writer) TrackerOption // default: os.Stderr

// Step lifecycle
func (t *Tracker) Step(message string) *Step
func (t *Tracker) Log(level slog.Level, msg string, args ...any)

// Step methods
func (s *Step) Update(detail string)         // update sub-status text
func (s *Step) Success(detail ...string)     // mark done
func (s *Step) Successf(format string, args ...any)
func (s *Step) Fail(err error)               // mark failed
func (s *Step) Failf(format string, args ...any)
func (s *Step) Warn(detail string)           // mark with warning
func (s *Step) Skip(reason string)           // mark skipped
func (s *Step) Duration() time.Duration      // elapsed time

// Convenience: complete current step and start next in one call
func (t *Tracker) NextStep(message string) *Step // calls current.Success(), then Step()

// Summary
func (t *Tracker) Summary() Summary
```

#### 3.3 Rendering — What Each State Looks Like

**Unordered mode (default):**

```
  •  Checking system requirements
  ⠙ Configuring network: resolving DNS...
```

After the running step completes:

```
  •  Checking system requirements
  ✓  Configuring network (2.3s)
  ⠹ Installing packages...
```

On failure:

```
  •  Checking system requirements
  ✗  Configuring network: connection refused
```

On skip:

```
  ◌  Configuring network (skipped: already configured)
```

On warning:

```
  ⚠  Configuring network: using fallback DNS
```

**Ordered mode:**

```
  [1/5] ✓  Checking system requirements (0.4s)
  [2/5] ⠙ Configuring network: resolving DNS...
  [3/5] ○  Installing packages
```

Note: in ordered mode, pending steps can optionally be shown ahead of time if `total` is known. This is a display option, not the default — by default, steps appear only when `Step()` is called.

**Non-TTY / piped output:**

```
[INFO]  Checking system requirements
[OK]    Configuring network (2.3s)
[FAIL]  Installing packages: permission denied
[SKIP]  Post-install cleanup (skipped: install failed)
```

**JSON mode (`--json`):**

```json
{"ts":"2025-04-02T14:30:01Z","step":1,"total":5,"status":"success","msg":"Checking system requirements","duration":"0.4s"}
{"ts":"2025-04-02T14:30:03Z","step":2,"total":5,"status":"fail","msg":"Configuring network","error":"connection refused","duration":"2.3s"}
```

---

### 4. Spinner

A lightweight goroutine-based spinner. Not a standalone component — it's internal to the Renderer, activated when a Step enters `StatusRunning`.

```go
type spinner struct {
    renderer *Renderer
    theme    *Theme
    frame    int
    ticker   *time.Ticker
    stopCh   chan struct{}
    mu       sync.Mutex
    text     string    // current line text (without spinner char)
}
```

**Behavior:**

- Started by `Step` when status transitions to `StatusRunning`.
- Goroutine ticks at `theme.SpinnerFPS`, calls `renderer.SetActiveLine()` with the next frame + current text.
- Stopped when step transitions to any terminal status.
- **Non-TTY: spinner goroutine is never started.** The running step is printed once as a static line.

**Frame rendering:**

```
⠙ Configuring network: resolving DNS...
^                                       
└─ spinner frame (colored with theme.Primary)

[2/5] ⠙ Configuring network: resolving DNS...
^     ^
│     └─ spinner frame
└─ step prefix (when ordered)
```

The spinner character replaces the status icon position. When the step completes, the final icon (✓, ✗, etc.) takes its place and the line is printed permanently via `PrintLine`.

---

### 5. Progress Bar

For operations with known completion percentage (file downloads, disk partitioning, image flashing).

```go
type ProgressBar struct {
    renderer *Renderer
    theme    *Theme
    total    int64
    current  int64
    width    int       // bar width in chars, auto-calculated from TermWidth
    label    string
    started  time.Time
}

func NewProgressBar(renderer *Renderer, theme *Theme, total int64, label string) *ProgressBar
func (p *ProgressBar) Set(n int64)
func (p *ProgressBar) Add(delta int64)
func (p *ProgressBar) Done()
```

**Rendering:**

```
  Flashing image  ████████████░░░░░░░░  62%  45.2 MB/s  ETA 12s
```

The progress bar uses `renderer.SetActiveLine()` and is mutually exclusive with the spinner — a step is either spinning (indeterminate) or showing progress (determinate). The `Step` API exposes this:

```go
step := tracker.Step("Flashing image")
bar := step.Progress(imageSize) // switches from spinner to progress bar
// ... in the write loop:
bar.Add(bytesWritten)
// ... when done:
step.Success("flashed 512 MB")
```

**Non-TTY rendering:**

```
[PROGRESS] Flashing image: 62% (45.2 MB/s)
```

Progress updates are throttled to one line per 5 seconds in non-TTY mode to avoid flooding logs.

---

### 6. slog Handler

The integration point for structured logging. This is a `slog.Handler` that routes log records through the Renderer, with awareness of the current step context.

#### 6.1 Architecture

```go
type Handler struct {
    inner    *charmlog.Logger  // charmbracelet/log as the formatting engine
    renderer *Renderer
    tracker  *Tracker          // may be nil (standalone logging mode)
    opts     HandlerOptions
}

type HandlerOptions struct {
    Level       slog.Level      // minimum level to display
    Verbose     bool            // if true, show all levels inline
    Format      OutputFormat    // Text (default), JSON, Logfmt
    AddSource   bool            // include caller file:line
}
```

#### 6.2 Custom Levels

Extend slog's level space for step-related events:

```go
const (
    LevelStep    slog.Level = slog.LevelInfo + 1  // step lifecycle events
    LevelSuccess slog.Level = slog.LevelInfo + 2  // step completed
    LevelSkip    slog.Level = slog.LevelInfo + 3  // step skipped
)
```

These levels get their own lipgloss styles via `charmbracelet/log`'s `Styles` system:

```go
styles := charmlog.DefaultStyles()
styles.Levels[LevelStep]    = lipgloss.NewStyle().SetString("STEP").Foreground(theme.Primary).Bold(true)
styles.Levels[LevelSuccess] = lipgloss.NewStyle().SetString(" OK ").Foreground(theme.Success).Bold(true)
styles.Levels[LevelSkip]    = lipgloss.NewStyle().SetString("SKIP").Foreground(theme.Muted)
```

#### 6.3 Behavior Modes

**Normal mode (verbose=false):**

- `slog.Debug` — suppressed unless a step fails, then flushed from the buffer.
- `slog.Info` — printed inline, formatted as a clean informational line (not a step).
- `slog.Warn` — printed inline with warning styling.
- `slog.Error` — printed inline with error styling.
- Step events — handled by the Tracker, not directly by slog calls.

**Verbose mode (verbose=true):**

- All levels print inline.
- `slog.Debug` lines are indented under the current step to show hierarchy.
- Structured key-value pairs are shown in charmbracelet/log's styled format.

**What verbose looks like:**

```
  ✓  Checking system requirements (0.4s)
  ⠙ Configuring network: resolving DNS...
     DEBUG  dns: querying A record  server=8.8.8.8 domain=gateway.local
     DEBUG  dns: response received  ip=192.168.1.50 ttl=300
  ✓  Configuring network (2.3s)
```

**Non-verbose, with failure (buffered logs flush):**

```
  ✓  Checking system requirements (0.4s)
  ✗  Configuring network: timeout after 30s
     ── diagnostic log ──────────────────────────────
     DEBUG  dns: querying A record  server=8.8.8.8 domain=gateway.local
     DEBUG  dns: no response after 10s, retrying  attempt=2
     DEBUG  dns: no response after 10s, retrying  attempt=3
     ERROR  dns: all retries exhausted
     ─────────────────────────────────────────────────
```

This is the key feature: **clean output on success, full diagnostics on failure, without needing to re-run with `--verbose`.**

#### 6.4 slog Integration

```go
// In your app's main():
theme := ui.DefaultTheme()
tracker := ui.NewTracker(theme, ui.WithStyle(ui.Ordered), ui.WithTotal(5))

handler := ui.NewHandler(tracker, ui.HandlerOptions{
    Level:   slog.LevelDebug, // capture everything (display controlled by verbose flag)
    Verbose: *verboseFlag,
})
slog.SetDefault(slog.New(handler))

// Now any library that uses slog will route through the UI system:
slog.Debug("dns: querying", "server", "8.8.8.8")  // captured, displayed per mode
slog.Info("connected to device", "ip", "192.168.1.50") // always shown
```

#### 6.5 Standalone Mode (No Tracker)

The handler works without a Tracker for simple tools that just want pretty logging:

```go
handler := ui.NewHandler(nil, ui.HandlerOptions{Level: slog.LevelInfo})
slog.SetDefault(slog.New(handler))
slog.Info("starting server", "port", 8080)
slog.Error("failed to bind", "err", err)
```

This gives you charmbracelet/log's colored output with your theme applied, without any step tracking.

---

### 7. Summary

After all steps complete, the Tracker can produce a summary.

```go
type Summary struct {
    Total     int
    Succeeded int
    Failed    int
    Warned    int
    Skipped   int
    Duration  time.Duration
    Errors    []StepError  // failed steps with their errors
}

type StepError struct {
    StepIndex int
    Message   string
    Err       error
    Logs      []logEntry   // buffered diagnostic logs for this step
}
```

**Rendering:**

```
  ─────────────────────────────────
  5 steps completed in 12.4s
  3 succeeded · 1 failed · 1 skipped

  Failed:
    [2/5] Configuring network: connection refused
```

---

## Additional Concerns

### Nested Steps

Some operations have natural sub-steps (e.g., "Provisioning device" contains "Partitioning", "Installing bootloader", "Configuring network"). Support one level of nesting:

```go
step := tracker.Step("Provisioning device")
sub := step.SubStep("Partitioning disk")
sub.Success()
sub = step.SubStep("Installing bootloader")
sub.Success()
step.Success("all sub-steps completed")
```

**Rendering:**

```
  ⠙ Provisioning device
     ✓  Partitioning disk (1.2s)
     ⠹ Installing bootloader...
```

Implementation: sub-steps are indented by 3 spaces beyond the parent. The parent step's spinner continues running while sub-steps execute. Only one level of nesting is supported — deeper nesting should use `slog.Debug` for detail.

---

### Timing

Every step automatically tracks `startedAt` (set when status becomes `StatusRunning`) and `finishedAt` (set on any terminal status). Duration is displayed on terminal states:

- Success: `✓ Configuring network (2.3s)`
- Fail: `✗ Configuring network (30.1s)`
- Skip: no duration shown (the step never ran)

Duration formatting: `<1s` shows milliseconds (`230ms`), `<60s` shows seconds with one decimal (`2.3s`), `≥60s` shows `1m 23s`.

---

### Error Context Accumulation

When `verbose=false`, slog records at Debug level are buffered per-step (attached to the currently active `Step.logBuffer`). On step failure, the buffer is flushed to stderr with a visual separator (see section 6.3). On step success, the buffer is discarded.

Buffer limits: maximum 100 entries per step, oldest entries dropped on overflow. Each entry stores the formatted string (pre-rendered by charmbracelet/log), not the raw slog.Record, to avoid holding references to large attributes.

---

### Width Awareness

The Renderer reads terminal width at initialization and on `SIGWINCH`. Step messages are truncated with ellipsis if they would cause line wrapping:

```
  [2/5] ⠙ Configuring network: resolving DNS for gateway.local wit…
```

Truncation formula: `available = termWidth - prefixWidth - iconWidth - durationWidth - 2 (padding)`. If `len(message + detail) > available`, truncate `detail` first, then `message`.

Progress bars adapt their bar width to the terminal width, maintaining space for the label, percentage, speed, and ETA.

---

### Signal Handling

The Tracker registers a `SIGINT` handler that:

1. Stops the active spinner.
2. Marks the current step as failed with "interrupted".
3. Prints the summary (showing which steps completed before interruption).
4. Exits with code 130 (standard for SIGINT).

This prevents leaving the terminal in a dirty state with a half-rendered spinner line.

```go
// Installed automatically by NewTracker, can be disabled:
func WithSignalHandling(enabled bool) TrackerOption
```

---

### Structured Output Mode

A `--json` flag switches all output to newline-delimited JSON. This applies to both step events and slog records:

```go
func WithFormat(f OutputFormat) TrackerOption

type OutputFormat int
const (
    FormatText OutputFormat = iota  // colored terminal output (default)
    FormatPlain                      // no color, no spinner, ASCII icons
    FormatJSON                       // NDJSON, one object per event
    FormatLogfmt                     // logfmt for slog records
)
```

JSON format uses a unified event schema:

```json
{"ts":"...","type":"step","step":2,"total":5,"status":"running","msg":"Configuring network","detail":"resolving DNS"}
{"ts":"...","type":"log","level":"DEBUG","msg":"dns: querying A record","server":"8.8.8.8"}
{"ts":"...","type":"step","step":2,"total":5,"status":"success","msg":"Configuring network","duration":"2.3s"}
{"ts":"...","type":"summary","total":5,"succeeded":3,"failed":1,"skipped":1,"duration":"12.4s"}
```

This enables piping to `jq`, ingestion by monitoring systems, and integration with CI/CD tooling.

---

## Usage Patterns

### Pattern 1: Simple provisioning workflow

```go
func main() {
    theme := ui.DefaultTheme()
    tracker := ui.NewTracker(theme,
        ui.WithStyle(ui.Ordered),
        ui.WithTotal(4),
        ui.WithVerbose(*verbose),
    )
    defer tracker.PrintSummary()

    handler := ui.NewHandler(tracker, ui.HandlerOptions{Level: slog.LevelDebug})
    slog.SetDefault(slog.New(handler))

    step := tracker.Step("Detecting device")
    dev, err := discover.FindDevice(ctx)
    if err != nil {
        step.Fail(err)
        return
    }
    step.Successf("found %s at %s", dev.Model, dev.IP)

    step = tracker.Step("Partitioning disk")
    bar := step.Progress(dev.DiskSize)
    if err := partition.Run(ctx, dev, bar); err != nil {
        step.Fail(err)
        return
    }
    step.Success()

    step = tracker.Step("Installing system")
    slog.Debug("selecting image", "arch", dev.Arch, "version", buildVersion)
    if err := install.Run(ctx, dev); err != nil {
        step.Fail(err)
        return
    }
    step.Success()

    step = tracker.Step("Configuring network")
    if dev.NetworkConfigured {
        step.Skip("already configured")
    } else {
        if err := network.Configure(ctx, dev); err != nil {
            step.Fail(err)
            return
        }
        step.Success()
    }
}
```

**Output (success):**

```
  [1/4] ✓  Detecting device: found NanoPi M6 at 192.168.1.50 (0.8s)
  [2/4] ✓  Partitioning disk (34.2s)
  [3/4] ✓  Installing system (2m 15s)
  [4/4] ◌  Configuring network (skipped: already configured)
  ─────────────────────────────────
  4 steps completed in 2m 50s
  3 succeeded · 0 failed · 1 skipped
```

### Pattern 2: Info-style unordered logging

```go
func main() {
    theme := ui.DefaultTheme()
    tracker := ui.NewTracker(theme) // unordered by default

    tracker.Step("Loading configuration").Success()
    tracker.Step("Connecting to MQTT broker").Success()

    step := tracker.Step("Collecting meter data")
    step.Update("processing telegram from 12345678")
    // ...
    step.Successf("collected %d telegrams", count)
}
```

**Output:**

```
  ✓  Loading configuration (12ms)
  ✓  Connecting to MQTT broker (0.3s)
  ✓  Collecting meter data: collected 847 telegrams (45.1s)
```

### Pattern 3: Standalone logging (no steps)

```go
func main() {
    theme := ui.DefaultTheme()
    handler := ui.NewHandler(nil, ui.HandlerOptions{
        Level: slog.LevelInfo,
    })
    slog.SetDefault(slog.New(handler))

    slog.Info("server starting", "port", 8080, "version", version)
    slog.Warn("TLS not configured, using plaintext")
    slog.Error("bind failed", "err", err)
}
```

**Output:**

```
  INFO  server starting  port=8080 version=1.2.3
  WARN  TLS not configured, using plaintext
  ERROR bind failed  err="address already in use"
```

This mode produces charmbracelet/log-style output with your theme colors. No step tracking, no spinners — just pretty structured logging.

### Pattern 4: Library code with slog

Library code doesn't need to know about the UI system. It uses standard `slog`:

```go
// Inside husar/discover package — no ui dependency
func FindDevice(ctx context.Context) (*Device, error) {
    slog.Debug("starting ARP scan", "interface", iface)
    slog.Debug("found candidate", "mac", mac, "ip", ip)
    slog.Info("device identified", "model", model)
    return &Device{...}, nil
}
```

When the calling app uses a `ui.Handler`, these records are captured and displayed according to the current mode (suppressed in normal mode, shown in verbose mode, flushed on failure). When used outside the UI system, they go through whatever handler is configured.

---

## File Structure

```
husar/ui/
├── theme.go          // Theme struct, DefaultTheme(), PlainTheme()
├── renderer.go       // Renderer, output coordination, active line management
├── spinner.go        // spinner goroutine, frame animation
├── tracker.go        // Tracker, Step, StepStatus, lifecycle management
├── progress.go       // ProgressBar
├── handler.go        // slog.Handler implementation
├── summary.go        // Summary rendering
├── format.go         // OutputFormat, JSON/Logfmt serialization
├── options.go        // TrackerOption, HandlerOptions, functional options
├── duration.go       // Duration formatting (230ms / 2.3s / 1m 23s)
├── doc.go            // Package documentation
└── ui_test.go        // Tests (use non-TTY renderer for deterministic output)
```

---

## Testing Strategy

- **Renderer tests**: Use a `bytes.Buffer` as the writer. Verify that `PrintLine` and `SetActiveLine` produce expected byte sequences. Test non-TTY mode (no ANSI codes).
- **Step lifecycle tests**: Verify state transitions, duration tracking, and buffer management. Test that completing a step stops the spinner and renders the final line.
- **slog handler tests**: Create handler with a buffer writer, emit records at various levels, verify formatted output. Test verbose vs. normal mode. Test buffer flush on failure.
- **Integration tests**: Run a mock workflow with Tracker + Handler, capture all output, verify end-to-end formatting.
- **Non-TTY tests**: Run the same workflows with `IsTTY=false`, verify clean line-by-line output without ANSI codes.
- **JSON format tests**: Verify each event type produces valid JSON, parseable with `encoding/json`.

Tests should not use actual terminal I/O. All components accept `io.Writer`, so inject `bytes.Buffer` everywhere.

---

## Design Decisions & Rationale

**Why not Bubble Tea?**
Our CLIs are non-interactive — they run operations and exit. Bubble Tea requires an event loop, takes over stdin/stdout, and adds significant complexity. Our tools need to coexist with pipes, redirects, and scripting. A goroutine-based spinner with a mutex is simpler and gives us full control.

**Why charmbracelet/log under the hood?**
It's already a `slog.Handler`, supports custom levels with custom lipgloss styles, handles text/JSON/logfmt formatting, and is maintained by the same team as lipgloss. We get structured logging with beautiful defaults and only need to add step-awareness on top.

**Why buffer debug logs per-step?**
Provisioning workflows can emit hundreds of debug lines. Showing them all clutters the output and hides the important information (which step succeeded, which failed). Buffering and flushing on failure gives the operator clean output on happy paths and full diagnostics on errors — without requiring a re-run.

**Why own stderr exclusively?**
The classic problem: two goroutines printing to stderr simultaneously produces garbled output. A spinner using `\r` and a log line using `\n` at the same time is even worse. The Renderer mutex is the simplest correct solution. All output goes through one serialization point.

**Why not `fmt.Fprintf(os.Stderr, ...)`?**
Direct writes bypass the Renderer and will corrupt spinner output. All application output must go through either the Tracker (`Step()`, `Step.Success()`, etc.) or `slog` (which routes through the Handler to the Renderer). The `ui` package does not export the Renderer's writer — this is intentional.
