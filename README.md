# 📘 way2tushar.NativeDateTimePicker

**Version:** 2.0.0  ·  **Author:** way2tushar  ·  **Unity:** 2021.3 LTS or newer (tested on Unity 6.3)

Native date and time pickers for **Android** and **iOS**, with an **Editor simulation** for testing.
One API, five modes, three ways to call it (callback, async/await, coroutine), plus a no-code component.

| Mode | Android | iOS |
|------|---------|-----|
| 📅 `Date` | Material calendar dialog | Wheels or inline calendar |
| ⏰ `Time` | Clock dialog (spinner when `minuteInterval` > 1) | Wheels |
| 🗓️ `DateAndTime` | Date dialog, then time dialog | Wheels or inline calendar + time |
| ⏲️ `CountdownTimer` | Hours/minutes spinner | Native countdown wheels |
| 📆 `YearAndMonth` | Month/year spinner | Native month/year wheels (iOS 17.4+; custom wheels on older) |

---

## ⚡ Quick start

```csharp
using way2tushar.NativeDateTimePicker;

// One line
DateTimePicker.PickDate(date => Debug.Log("Picked " + date.ToShortDateString()));

// Full control, callback style
DateTimePicker.Show(new DateTimePickerRequest(PickerMode.DateAndTime)
{
    title = "Meeting time",
    min = DateTime.Now,
    max = DateTime.Now.AddMonths(3),
    minuteInterval = 15,
}, result =>
{
    if (result.IsSuccess) Debug.Log(result.dateTime);
});
```

### No code: `DateTimePickerField` component
1. **Add Component ▸ Native DateTime Picker ▸ Date Time Picker Field**.
2. Set a Button's **On Click** to `DateTimePickerField.Open`.
3. Bind **On Value Text** to your `Text` / `TMP_Text` → `text`.

It remembers the picked value, formats it (`format`, e.g. `yyyy-MM-dd`), and also exposes `onSelected` and `onCanceled`.

---

## 🧠 API

### Three ways to show a picker

```csharp
// 1. Callback: returns immediately
DateTimePicker.Show(request, result => { ... });
DateTimePicker.Show(request, onSelected: dt => { }, onCanceled: () => { }, onError: msg => { });

// 2. async / await
DateTimePickerResult result = await DateTimePicker.ShowAsync(request, cancellationToken);

// 3. Coroutine
var op = DateTimePicker.Show(request);
yield return op;
Debug.Log(op.Result);
```

`Show` returns a `DateTimePickerOperation` with `IsDone`, `Result`, `Task`, a `Completed` event and `Cancel()`.

### Shortcuts
`PickDate`, `PickTime`, `PickDateTime`, `PickYearMonth` (each takes `Action<DateTime>`) and `PickCountdown` (takes `Action<TimeSpan>`). They call back only on success.

### Closing from code
```csharp
var op = DateTimePicker.Show(request);
op.Cancel();                 // close this picker
DateTimePicker.Dismiss();    // close whatever picker is open
await DateTimePicker.ShowAsync(request, cts.Token);   // cancelling the token closes it too
```
A closed picker reports `PickerStatus.Canceled`.

### Global events
Raised for **every** picker, on the main thread. Useful for analytics, pausing gameplay, or UI binding.

| Event | Signature |
|-------|-----------|
| `Opened` | `Action<DateTimePickerRequest>` |
| `DateTimeSelected` | `Action<DateTime>` (all modes except countdown) |
| `CountdownSelected` | `Action<int>` (seconds) |
| `Canceled` | `Action` |
| `Failed` | `Action<string>` |
| `Completed` | `Action<DateTimePickerResult>` (always, last) |

Also: `DateTimePicker.IsShowing`, `DateTimePicker.IsSupported`.
An exception in your handler is logged and never breaks the picker or other listeners.

---

## 📤 `DateTimePickerRequest`

| Field | Default | Description |
|-------|---------|-------------|
| `mode` | `DateAndTime` | Picker type |
| `title` | none | Dialog title |
| `initial` | now | Starting value (clamped into the range) |
| `min` / `max` | none | Allowed range. **Results are always clamped into it.** |
| `minuteInterval` | 1 | Minute step, rounded to a divisor of 60 (1, 2, 3, 4, 5, 6, 10, 12, 15, 20, 30) |
| `countdownMinutesInitial` | 0 | Initial countdown duration |
| `clockFormat` | `System` | `System`, `Hour12`, `Hour24`. Keeps the user's language. |
| `theme` | `System` | `System`, `Light`, `Dark` |
| `iosStyle` | `Wheels` | `Wheels` or `Calendar` (iOS 14+ inline calendar) |
| `okButtonText` / `cancelButtonText` | localized | Custom button labels |
| `firstDayOfWeek` | device | `DayOfWeek?` for calendars |
| `cancelOnTapOutside` | `true` | Tap outside cancels |
| `keepAppRunning` | `true` | Android: keep Unity running while the dialog is open (see notes) |

## 📥 `DateTimePickerResult`

| Member | Description |
|--------|-------------|
| `status` | `Success`, `Canceled` or `Error` |
| `dateTime` | Picked local time. `Date`/`YearAndMonth` have time 00:00, `YearAndMonth` has day 1. |
| `countdownSeconds` / `Countdown` | Countdown duration |
| `errorMessage` | Set on `Error` |
| `IsSuccess`, `IsCanceled` | Shortcuts |

`ShowAsync` never throws. Problems come back as `Error`: invalid range, another picker already open, or a native failure.

---

## 🖥️ Editor simulation
In the Editor a small window stands in for the native picker. To test flows without clicking, use
**Tools ▸ Native DateTime Picker ▸ Editor Simulation**: *Show Picker Window*, *Auto Confirm*, *Auto Cancel* or *Auto Error*.

## 🧩 Example scene
`Example/Scenes/ExampleScene.unity` tries every mode, option and API style. It also has a **Self-test** button that checks validation, one-at-a-time, `Cancel()`, `Dismiss()` and token cancellation on the device.

---

## 🧾 Notes

- **One picker at a time.** A second `Show` while one is open returns `Error` ("Another picker is already open.").
- **Call from the main thread.** Callbacks and events always run on the main thread.
- **Android focus:** Unity pauses its player loop while a native dialog has focus unless `Application.runInBackground` is on. With `keepAppRunning = true` (default) it is turned on while the picker is open, then restored. Coroutines, timers and `Dismiss()` keep working during that time.
- **Android `minuteInterval`:** the Material clock can't step minutes, so a spinner is used when the step is above 1.
- **Android ranges:** dates outside `min`/`max` are greyed out. Times can't be limited in the dialog, so they are clamped in the result.
- No setup is needed: no manifest changes, no extra permissions, no Gradle dependencies.

## 📂 Folder structure
```
way2tushar.NativeDateTimePicker/
├── Runtime/            DateTimePicker, request/result types, operation, DateTimePickerField, bridges  (asmdef)
├── Editor/             Editor simulation window + menu                                              (asmdef)
├── Plugins/Android/    NativeDateTimePicker.java
├── Plugins/iOS/        NativeDateTimePicker.mm
└── Example/            Demo scene + script                                                          (asmdef)
```

See **CHANGELOG.md** for what changed and how to upgrade from 1.x.

© 2025–2026 way2tushar
