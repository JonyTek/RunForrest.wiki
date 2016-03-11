This guide will get you up and running in just a few lines of code.

NUGET ########

#### 1. Call Run Forrest from Main

Initialise Run Forrest passing in a generic type argument so that your tasks can be discovered. Run Forrest will perform an assembly scan locating all methods declared as tasks.

```csharp
static void Main(string[] args)
{
    RunForrest.Run<MyTaskClass>(args);
}
```

#### 2. Declare a Task
Any method can be a Task, just decorate with the ```[Task]``` attribute. This attribute does not require any parameters to be passed in but it is recommended passing an alias at least. The alias allows you to call these methods from the command line. If no alias is set the alias will fall back to the method name. 
```csharp
public class BasicTask
{
    private const string TaskName = "basictask";

    private const string TaskDescription = "basic task description";

    //Task attribute
    [Task(TaskName, TaskDescription)]
    public void DoSomething()
    {
        Console.WriteLine("Run Forrest Run...")
    }
}
```

#### 3. Run from you console
'runforrest' will be the name of your .exe
```sh
$ runforrest basictask
```