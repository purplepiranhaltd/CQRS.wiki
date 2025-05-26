![Logo](https://raw.githubusercontent.com/purplepiranhaltd/cqrs/refs/heads/main/assets/package-icon.jpg)

## Defining a Command
A command can be defined with or without parameters, and with or without a return type. Note, when using a return type it is common to use this only to return an identifier. E.g. when adding a record to a database returning the record id as a guid or int value.
```
// Without parameters
public record TestAlarmCommand() : ICommand;

// With parameters
public record SoundAlarmCommand(int Volume) : ICommand;

// With return value
public record RecordAlarmSoundedCommand() : ICommand<Guid>;
```
## Handling a Command

A command handler needs to be defined for each command. It's a matter of preference as to whether to include this in the same file as the command or in its own file.
```
public class TestAlarmCommandHandler : ICommandHandler<TestAlarmCommand>
{
    public async Task<Result> ExecuteAsync(
        TestAlarmCommand command, 
        CancellationToken cancellationToken = default
    )
    {
        await SoundAlarmFor10Seconds();
        
        if (AlarmWorked())
           return Result.SuccessResult();

        return Result.FailureResult(new AlarmBrokenFailure());
    }
}

public class SoundAlarmCommandHandler : ICommandHandler<SoundAlarmCommand>
{
    public async Task<Result> ExecuteAsync(
        SoundAlarmCommand command, 
        CancellationToken cancellationToken = default
    )
    {
        await TurnOnAlarm(volume: command.Volume);
        
        if (AlarmSounding())
           return Result.SuccessResult();

        return Result.FailureResult(new AlarmBrokenFailure());
    }
}

public class RecordAlarmSoundedCommandHandler : ICommandHandler<RecordAlarmSoundedCommand, Guid>
{
    public async Task<Result<Guid>> ExecuteAsync(
        RecordAlarmSoundedCommand command, 
        CancellationToken cancellationToken = default
    )
    {
        var alarmActivation = new AlarmActivation(DateTime.UtcNow)

        dbcontext.Set<AlarmActivations).Add();
        await dbContext.SaveChangesAsync();

        return Result.SuccessResult(alarmActivation.Id)
    }
}
```

## Executing a Command
Commands are executed by a Command Executor.
```
public class AlarmController
{
    private readonly CommandExecutor _commandExecutor;
    public AlarmController(
        CommandExecutor commandExecutor
    )
    {
        _commandExecutor = commandExecutor;
    }

    [HttpPost]
    public async Task<IActionResult> TestFireAlarm()
    {
        var testFireAlarmCommand = new TestFireAlarmCommand();
        var testFireAlarmResult = await _commandExecutor.Execute(command);

        if (testFireAlarmResult.IsFailure)
            return RedirectToAction("FireAlarmNotWorking");

        var recordActivationCommand = new RecordAlarmSoundedCommand();
        var recordActivationResult = await _commandExecutor.Execute(command);

        if (testFireAlarmResult.IsFailure)
        {
            // do some logging and return with an error message
        }

        // test successful - return all ok
        return View("OK");
    }
}
```
