## Execute command via system shell interpreter

If you need to execute a command via the default shell interpreter of the operating system, use the function below.

```csharp
class Shell
{
    public static int ExecuteCommand(string command);
}
```

This command calls the `system` function of the standard C Library of your Operating System. This means `msvcrt` on Windows and `glibc` on GNU/Linux. 