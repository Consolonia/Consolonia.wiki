# Errors and Exceptions in Consolonia

This document describes how errors and exceptions work in Consolonia applications — how they are raised and how to handle or suppress them.

## Table of Contents

- [Avalonia Exception Handlers](#avalonia-exception-handlers)
- [Unsupported Operations](#unsupported-operations)
- [Unobserved Task Exceptions and AppDomain](#unobserved-task-exceptions-and-appdomain)
- [Avalonia Log Errors as Exceptions](#avalonia-log-errors-as-exceptions)

---

## Avalonia Exception Handlers

Consolonia is built on top of Avalonia. Before reading further, familiarise yourself with the standard Avalonia exception handling mechanisms:

- [Handling unhandled exceptions](https://docs.avaloniaui.net/docs/app-development/setting-unhandled-exceptions) — covers `Dispatcher.UIThread.UnhandledException`, `AppDomain.CurrentDomain.UnhandledException`, `TaskScheduler.UnobservedTaskException`, and wrapping `Main` in a try-catch.
- [Logging errors and warnings](https://docs.avaloniaui.net/docs/app-development/logging-errors-and-warnings) — covers Avalonia's built-in `Logger` infrastructure.

All of these mechanisms apply in Consolonia applications as well.

---

## Unsupported Operations

A terminal/console environment cannot support every Avalonia rendering or input operation (for example, rounded corners, bitmaps, or certain key sequences). By default, when Consolonia encounters such a request, **it silently ignores it**. This keeps the application running, but it also means problems can go unnoticed: something may not be rendered or input may be lost, and the user will have no indication that anything is wrong.

It is therefore recommended to call `.ThrowOnErrors()` on your `AppBuilder`, which makes every unsupported operation throw a `ConsoloniaNotSupportedException` immediately instead of being swallowed silently:

```csharp
public static AppBuilder BuildAvaloniaApp()
    => AppBuilder.Configure<MyApp>()
        .UseConsolonia()
        .UseAutoDetectedConsole()
        .ThrowOnErrors();
```

If you need finer control, you can independently toggle which categories of unsupported operations are silently ignored. `.ThrowOnErrors()` sets both `UnsafeRendering` and `UnsafeInput` to `false`; you can also configure them individually:

```csharp
public static AppBuilder BuildAvaloniaApp()
    => AppBuilder.Configure<MyApp>()
        .UseConsolonia()
        .UseAutoDetectedConsole()
        .WithConsoloniaPlatformSettings(settings =>
        {
            settings.UnsafeRendering = false; // throw on unsupported rendering
            settings.UnsafeInput = true;      // keep input lenient
        });
```

| Property | Default | Effect |
|---|---|---|
| `UnsafeRendering` | `true` | Unsupported rendering operations (shapes, geometry, bitmaps, etc.) are silently ignored. |
| `UnsafeInput` | `true` | Unrecognized key sequences are silently mapped to `Key.None`. |

If you need to handle a specific unsupported operation rather than throw or silently ignore it, subscribe to the `ConsoloniaPlatform.NotSupported` static event. This lets you intercept the request and provide a fallback value:

```csharp
ConsoloniaPlatform.NotSupported += OnNotSupported;

private static void OnNotSupported(NotSupportedRequest request)
{
    switch (request.ErrorCode)
    {
        case NotSupportedRequestCode.InputNotSupported:
            // Map unrecognized input to a specific key
            request.SetHandled(Key.None);
            break;

        case NotSupportedRequestCode.DrawingBoxShadowNotSupported:
            // No return value needed for void operations
            request.SetHandled();
            break;
    }
}
```

Each `NotSupportedRequest` exposes:

| Member | Description |
|---|---|
| `ErrorCode` | A `NotSupportedRequestCode` value identifying the operation. |
| `Information` | Read-only collection of input values related to the request. |
| `Handled` | Whether any handler has called `SetHandled`. |
| `Result` | The value provided by `SetHandled`. |
| `SetHandled(object result = null)` | Marks the request as handled and provides the fallback result. |

The value passed to `SetHandled` must be compatible with the return type Consolonia expects for that operation. If the type is wrong, an `InvalidOperationException` is thrown explaining the expected type.

---

## Unobserved Task Exceptions and AppDomain

Both Consolonia and Avalonia use async tasks internally. Exceptions thrown inside tasks that are never awaited are "unobserved" and would normally be swallowed silently by the .NET runtime. To surface them, subscribe to `TaskScheduler.UnobservedTaskException` at the start of your application:

```csharp
[STAThread]
private static void Main(string[] args)
{
    TaskScheduler.UnobservedTaskException += (sender, eventArgs) =>
    {
        // Re-throw on a thread pool thread so the exception is reported clearly
        ThreadPool.QueueUserWorkItem(_ =>
            throw new InvalidOperationException(
                "An unobserved task exception occurred.", eventArgs.Exception));
    };

    BuildAvaloniaApp().StartWithConsoleLifetime(args);
}
```

For exceptions on non-UI, non-task threads, the standard .NET `AppDomain.CurrentDomain.UnhandledException` event applies. Note that this event does not necessarily crash the process immediately — you can freeze the crashing thread by calling `Thread.Join()` on it, which keeps the application alive long enough to log or display the error:

```csharp
AppDomain.CurrentDomain.UnhandledException += (sender, e) =>
{
    var exception = e.ExceptionObject as Exception;
    // Log or display the error here

    if (e.IsTerminating)
    {
        if (Thread.CurrentThread == _mainThread)
                    return;
        
        // Freeze the crashing thread to prevent immediate process exit,
        // giving other threads (e.g. the UI) time to handle the situation.
        Thread.CurrentThread.Join();
    }
};
```

---

## Avalonia Log Errors as Exceptions

Besides errors that occur inside Consolonia itself, sometimes errors happen inside Avalonia — these are reported via Avalonia's own `Logger` infrastructure rather than as thrown exceptions. By default such log messages are silently lost in a Consolonia app.

Consolonia provides an `ExceptionSink` that bridges Avalonia logging into exceptions: it listens for any Avalonia log message at `Error` or `Fatal` level and rethrows it as a `ConsoloniaException` on a `ThreadPool` thread, crashing the application unless handled.

Enable it by calling `.LogToException()` on your `AppBuilder`:

```csharp
public static AppBuilder BuildAvaloniaApp()
    => AppBuilder.Configure<MyApp>()
        .UseConsolonia()
        .UseAutoDetectedConsole()
        .LogToException();  // Avalonia Error/Fatal log messages become exceptions
```

> **Note:** Consolonia itself also uses Avalonia's `Logger` internally for certain error conditions. With `.LogToException()` enabled, those internal log-based errors will surface as exceptions as well.
