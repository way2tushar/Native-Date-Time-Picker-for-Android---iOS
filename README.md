
# 📘 way2tushar.NativeDateTimePicker — Documentation

**Version:** 1.1.2  
**Author:** way2tushar  
**License:** Free for personal & commercial use  

---

## 🧭 Overview

`way2tushar.NativeDateTimePicker` is a **cross-platform native plugin** for Unity  
that provides a **native-looking Date and Time Picker** on both **Android** and **iOS**,  
with a full **Unity Editor simulation** for testing.

It supports 5 picker modes:
1. 📅 **Date** – pick a calendar date  
2. ⏰ **Time** – pick a time of day  
3. 🗓️ **Date & Time** – pick both date and time  
4. ⏲️ **Countdown Timer** – pick duration (hours & minutes)  
5. 📆 **Year & Month** – pick only year and month  

---

## 🖥️ Supported Platforms

| Platform | Native UI | Notes |
|-----------|------------|-------|
| **Unity Editor** | ✅ Editor Simulation Window | Works in play mode for quick testing |
| **Android** | ✅ Uses native dialogs | `DatePickerDialog`, `TimePickerDialog`, or custom `AlertDialog` |
| **iOS** | ✅ Uses `UIDatePicker` | Compact card UI, supports all modes |
| **Windows/macOS** | ⚠️ Unsupported | Returns “Platform not supported” |

---

## 🧩 Folder Structure

```
Assets/
 └── way2tushar.NativeDateTimePicker/
      ├── Editor/
      │    └── DateTimePickerEditorWindow.cs
      ├── Example/
      │    ├── Scenes/
      │    │    └── ExampleScene.unity
      │    └── Scripts/
      │         └── PickerTestUI.cs
      ├── Plugins/
      │    └── iOS/
      │         └── NativeDateTimePicker.mm
      └── Runtime/
           ├── Android/
           │    └── AndroidBridge.cs
           ├── iOS/
           │    └── IOSBridge.cs
           └── DateTimePicker.cs
```

---

## ⚙️ Installation

1. Import `way2tushar.NativeDateTimePicker_v1.1.2.unitypackage`  
   *(or unzip and place folders under your project’s `Assets/`)*  
2. Enable Android or iOS build support in Unity Hub.
3. (iOS only) Ensure Objective-C++ files are allowed in your build.  
   The plugin uses `NativeDateTimePicker.mm`.

---

## 🧠 API Overview

### `DateTimePicker.ShowAsync(DateTimePickerRequest request)`
Launches the native picker and returns a `Task<DateTimePickerResult>` asynchronously.

**Namespace:**
```csharp
using way2tushar.NativeDateTimePicker;
```

---

### 📤 Request Class — `DateTimePickerRequest`

| Field | Type | Description |
|-------|------|--------------|
| `mode` | `PickerMode` | Picker type (Date, Time, etc.) |
| `title` | `string` | Title shown on dialog (optional) |
| `initial` | `DateTime?` | Starting date/time |
| `min` | `DateTime?` | Minimum allowed date/time |
| `max` | `DateTime?` | Maximum allowed date/time |
| `minuteInterval` | `int` | Step for minutes (1–30) |
| `countdownMinutesInitial` | `int` | Initial countdown value |
| `use24HourClock` | `bool` | Use 24-hour mode (true) or 12-hour AM/PM (false) |

---

### 📥 Result Class — `DateTimePickerResult`

| Field | Type | Description |
|--------|------|-------------|
| `status` | `PickerStatus` | `Success`, `Canceled`, or `Error` |
| `dateTime` | `DateTime` | Selected date/time |
| `countdownSeconds` | `int` | Duration in seconds (for countdown) |
| `errorMessage` | `string` | Error text (if any) |

---

### 🧱 Enums

```csharp
public enum PickerMode
{
    Date,          // Calendar only
    Time,          // Time of day
    DateAndTime,   // Combined picker
    CountdownTimer,// Duration picker
    YearAndMonth   // Month & Year only
}

public enum PickerStatus
{
    Success,
    Canceled,
    Error
}
```

---

## 🧩 Sample Usage

### 🔹 Common Setup
```csharp
using UnityEngine;
using way2tushar.NativeDateTimePicker;
using System;
using System.Threading.Tasks;
```

Then in any `MonoBehaviour`:

```csharp
public async void OpenDatePicker()
{
    var request = new DateTimePickerRequest
    {
        mode = PickerMode.Date,
        title = "Select Your Birthday",
        initial = DateTime.Now,
        min = DateTime.Now.AddYears(-100),
        max = DateTime.Now
    };

    var result = await DateTimePicker.ShowAsync(request);
    if (result.status == PickerStatus.Success)
        Debug.Log("Selected Date: " + result.dateTime.ToShortDateString());
    else
        Debug.Log("Picker closed: " + result.status);
}
```

---

### 📅 1. Date Picker
```csharp
var request = new DateTimePickerRequest {
    mode = PickerMode.Date,
    title = "Pick a Date",
    initial = DateTime.Now.AddDays(1),
    min = DateTime.Now.AddYears(-5),
    max = DateTime.Now.AddYears(5)
};
var result = await DateTimePicker.ShowAsync(request);
Debug.Log($"Date picked: {result.dateTime:yyyy-MM-dd}");
```

---

### ⏰ 2. Time Picker
```csharp
var request = new DateTimePickerRequest {
    mode = PickerMode.Time,
    title = "Pick a Time",
    use24HourClock = true,
    minuteInterval = 5
};
var result = await DateTimePicker.ShowAsync(request);
Debug.Log($"Time picked: {result.dateTime:HH:mm}");
```

---

### 🗓️ 3. Date & Time Picker
```csharp
var request = new DateTimePickerRequest {
    mode = PickerMode.DateAndTime,
    title = "Choose Meeting Schedule",
    initial = DateTime.Now,
    minuteInterval = 10
};
var result = await DateTimePicker.ShowAsync(request);
Debug.Log($"Meeting: {result.dateTime:yyyy-MM-dd HH:mm}");
```

---

### ⏲️ 4. Countdown Timer
```csharp
var request = new DateTimePickerRequest {
    mode = PickerMode.CountdownTimer,
    title = "Set Timer",
    countdownMinutesInitial = 15
};
var result = await DateTimePicker.ShowAsync(request);
if (result.status == PickerStatus.Success)
{
    var ts = TimeSpan.FromSeconds(result.countdownSeconds);
    Debug.Log($"Timer duration: {ts.Hours:D2}:{ts.Minutes:D2}");
}
```

---

### 📆 5. Year & Month Picker
```csharp
var request = new DateTimePickerRequest {
    mode = PickerMode.YearAndMonth,
    title = "Select Month & Year",
    initial = DateTime.Now,
    min = DateTime.Now.AddYears(-3),
    max = DateTime.Now.AddYears(5)
};
var result = await DateTimePicker.ShowAsync(request);
if (result.status == PickerStatus.Success)
    Debug.Log($"Selected: {result.dateTime:MMMM yyyy}");
```

---

## 🧩 Example Scene
Import `Example/Scenes/ExampleScene.unity` and play it.  
It contains `PickerTestUI.cs` to test all modes visually.

---

## 🧾 Notes

- Requires .NET 4.x scripting runtime (Unity 2018+)
- CountdownTimer returns duration, not a wall-clock time.
- Year & Month always sets day = 1.
- Works with min/max date ranges and custom dialog titles.

---

## 🧩 Summary

| Feature | Supported |
|----------|------------|
| Native Android picker | ✅ |
| Native iOS picker | ✅ |
| Editor testing window | ✅ |
| Year & Month picker | ✅ |
| Countdown Timer | ✅ |
| Custom dialog titles | ✅ |
| Min/Max date range | ✅ |
| Thread-safe async | ✅ |
| Source code included | ✅ |

---

© 2025 way2tushar — All rights reserved.
