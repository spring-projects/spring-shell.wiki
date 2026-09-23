This guide aims at helping you migrate your Spring Shell applications from v3 to v4. It covers the main breaking changes and deprecations introduced in Spring Shell v4.

‼️ Please make sure to upgrade your applications to the latest Spring Shell v3.4.x **before** migrating to Spring Shell v4.

If a change is missing, please report it by opening an issue on GitHub.

## Dependency upgrades

Spring Shell 4 is based on Spring Framework 7. Spring Boot support in Spring Shell now requires Spring Boot 4+. Please make sure to upgrade your dependencies accordingly.

## Module changes

- The `spring-shell-core` module does NOT depend on Spring Boot anymore. If you are using Spring Shell in a Spring Boot application, please add an explicit dependency to `spring-shell-core-autoconfigure` or one of the [Spring Shell starters](https://github.com/spring-projects/spring-shell/tree/main/spring-shell-starters).
- All [Spring Shell starters](https://github.com/spring-projects/spring-shell/tree/main/spring-shell-starters) now import `spring-boot-starter`, so there is no need to import `spring-boot-starter` anymore when using a Spring Shell starter.
- The `spring-shell-core` module does NOT depend on JLine anymore. By default, the core module uses the system's `java.io.Console` defined in the JDK. If you want to use the JLine console, please add an explicit dependency to `spring-shell-jline`.
- The modules `spring-shell-standard` and `spring-shell-standard-commands` have been merged in the `spring-shell-core` module. You do not need to add any explicit dependency to these modules anymore.
- The module `spring-shell-table` has been merged in `spring-shell-jline`. You do not need to add any explicit dependency to this module anymore if you are using JLine.
- The module `spring-shell-autoconfigure` has been renamed to `spring-shell-core-autoconfigure`.

## Declarative command definition and registration

#### Removal of legacy annotations

The legacy annotations `@ShellComponent`, `@ShellMethod`, `@ShellOption` and related annotations that were deprecated in v3 have been removed in v4. Please use the new annotations `@Command`, `@Option`, `@Argument` and other annotations defined in `org.springframework.shell.core.command.annotation` of the `spring-shell-core` module.

#### Command definition

It is not possible to use the `@Command` annotation on a top-level class anymore. The following confusing (!) usage is no longer supported:

```java
@Command
class Example {

    @Command(command = "example")
    public String example() {
        return "Hello";
    }
}
```

Moreover, the attribute `command` of the `@Command` annotation has been renamed to `name` for better clarity.
However, annotated methods should still be defined in a Spring-managed bean (e.g., `@Component`, `@Service`, etc.).

Typically, related commands are defined and grouped in a dedicated class. For example:

```java
@Component
public class GitHubCommands {

   private boolean loggedIn = false;
    
   @Command(name = { "github", "auth", "login" }, description = "Login to GitHub", group = "GitHub Authentication Commands")
   public void githubLogin(CommandContext commandContext) {
      PrintWriter writer = commandContext.outputWriter();
      writer.println("Logging in to GitHub...");
      writer.flush();
      // Simulate login process
      this.loggedIn = true;
   }


   @Command(name = { "github", "auth", "logout" }, description = "Logout from GitHub", group = "GitHub Authentication Commands")
   public void githubLogout(CommandContext commandContext) {
      PrintWriter writer = commandContext.outputWriter();
      writer.println("Logging out from GitHub...");
      writer.flush();
      // Simulate logout process
      this.loggedIn = false;
   }
   
}
```

This is useful to share state between commands.

### Command grouping

In v3, it was possible the use the `@Command` annotation on a class to group commands together.

This is not possible anymore in v4 (the `@Command` annotation can only be used on methods), and a new annotation named `@CommandGroup` has been introduced to group commands in the same class. Here is an example:

```java
//v3
@Command(command = "github auth", group = "Github Authentication Commands")
public class GitHubCommands {

    @Command(command = "login", description = "Login to GitHub.")
    public void login() {
        // ...
    }

    @Command(command = "logout", description = "Logout from GitHub.")
    public void logout() {
        // ...
    }
    
}
```

```java
//v4
@CommandGroup(prefix = "github auth", name = "Github Authentication Commands")
public class GitHubCommands {

    @Command(name = "login", description = "Login to GitHub.")
    public void login() {
        // ...
    }

    @Command(name = "logout", description = "Logout from GitHub.")
    public void logout() {
        // ...
    }
    
}
```

#### Command Registration

In Spring Shell 3, it was required to use `@EnableCommand` or `@CommandScan` **even when** using Spring Boot. This is NOT the opinionated Boot way of discovering/doing things, and is not consistent with the rest of the portfolio.

In Spring Shell 4, if you are using Spring Boot, command scanning is automatically enabled (and therefore, `@CommandScan` was removed). You do not need to add any explicit annotation to your configuration anymore. For example:

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.shell.core.command.annotation.Command;
import org.springframework.shell.core.command.annotation.Option;

@SpringBootApplication
public class SpringShellApplication {

	public static void main(String[] args) {
		SpringApplication.run(SpringShellApplication.class, args);
	}

	@Command
	public void hi() {
		System.out.println("Hello world!");
	}

}
```

However, if you are **not** using Spring Boot, you still need to use `@EnableCommand` to enable command discovery. For example:

```java
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.shell.core.ShellRunner;
import org.springframework.shell.core.command.annotation.Command;
import org.springframework.shell.core.command.annotation.EnableCommand;
import org.springframework.shell.core.command.annotation.Option;

@EnableCommand(SpringShellApplication.class)
public class SpringShellApplication {

	public static void main(String[] args) throws Exception {
		ApplicationContext context = new AnnotationConfigApplicationContext(SpringShellApplication.class);
		ShellRunner runner = context.getBean(ShellRunner.class);
		runner.run(args);
	}

	@Command
	public void hi() {
		System.out.println("Hello world!");
	}

}
```

The main issues related to this change are https://github.com/spring-projects/spring-shell/issues/1158 and https://github.com/spring-projects/spring-shell/issues/1206.

#### Command Customization

In Spring Shell 3, customizing commands required a number of different annotations, which was confusing to many users. In Spring Shell 4, all command-related customizations are done via the `@Command` annotation and its attributes.
For example, customizing command availability can be done via a single annotation instead of two annotations:

```java
// v3
@Command(name = "download")
@CommandAvailability("loginAvailabilityProvider")
public void downloadCommand() {
    // command implementation
}


// v4
@Command(name = "download", availabilityProvider = "loginAvailabilityProvider")
public void downloadCommand() {
    // command implementation
}
```

The same applies to other customizations such as exception mapping to exit codes, command completion, etc.

#### Command options

In Spring Shell 4, command options can have only a single value of short/long options names. Please refer to https://github.com/spring-projects/spring-shell/issues/1220 for more details about this change and reason behind it.

Moreover, option labels were removed as they are not used to order/filter/group options and only used for the help string. In Spring Shell 4, options can only have a single short/long name.

#### Command completion

In Spring Shell 3, the fact that option completion was separate for each option had (apart from having to define several completer beans for a single command) a big limitation as it was impossible to provide cross-options completion.

In Spring Shell 4, command completion is centralized and customizable at the command-level by providing a custom `CompletionProvider`. Here is an example:

```java
enum Gender {
	MALE, FEMALE
}

@Command(name = "hello", description = "Say hello to a given name", group = "Greetings",
	help = "A command that greets the user with 'Hello ${name}!'. Usage: hello [-g | --gender]=<gender> [-n | --name]=<name>",
	completionProvider = "helloCompletionProvider")
public void sayHello(
	@Option(shortName = 'n', longName = "name", description = "the name of the person to greet", defaultValue = "World") String name,
	@Option(shortName = 'g', longName = "gender", description = "the gender of the person to greet") Gender gender) {
	String prefix = switch (gender) {
		case MALE -> "Mr. ";
		case FEMALE -> "Ms. ";
	};
	System.out.println("Hello " + prefix + name + "!");
}

@Bean
public CompletionProvider helloCompletionProvider() {
	// if gender is female, suggest "Alice" and "Eve", otherwise suggest "Bob" and "Charlie"
	return completionContext ->
	{
		CommandOption commandOption = completionContext.getCommandOption();
		// check option name and value and return appropriate proposals
		return List.of();
	};
}
```

The `@OptionValues` annotation is not used anymore and therefore has been removed.

## Programmatic command definition and registration

In Spring Shell 4, the APIs for programmatic command definition and registration have been revamped to align with the new declarative command definition approach.
The main entry point for programmatic command registration is the `CommandRegistry` interface. You can create commands using the `Command.Builder` class and register them with the `CommandRegistry`. For example:

```java
@Bean
public Command myCommand() {
	return Command.builder().name("mycommand").execute(context -> {
		context.outputWriter().println("This is my command!");
	});
}
```

With Spring Shell 4, programmatic command registration is simplified and more consistent with the declarative approach and any bean of type `Command` will be automatically registered as a command.

Please refer to the [official documentation](https://docs.spring.io/spring-shell/reference/4.0/commands/registration.html#commands-registration-programmatic) for more details and examples.

## Shell definition

In Spring Shell 4, it is not possible to use several `ShellRunner` implementations in the same application anymore. This was confusing both in terms of configuration and usage. You can obviously still define multiple shell implementations in the same context if you want, however, you will need to choose which one to use at startup time.

Spring Shell 4 provides 3 implementations of the `ShellRunner` interface out of the box:

- `SystemShellRunner`: A interactive shell implementation based on the standard Java Console (requires no additional dependency). This is a new addition in Spring Shell v4.
- `JLineShellRunner`: A interactive shell implementation based on JLine (requires `spring-shell-jline` dependency).
- `NonInteractiveShellRunner`: A non-interactive shell implementation that is designed for scripting and automation scenarios.

By default, Spring Shell will use the `SystemShellRunner` implementation when using the `@EnableCommand` annotation:

```java
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.shell.core.ShellRunner;
import org.springframework.shell.core.command.annotation.Command;
import org.springframework.shell.core.command.annotation.EnableCommand;

@EnableCommand(SpringShellApplication.class)
public class SpringShellApplication {

	public static void main(String[] args) throws Exception {
		ApplicationContext context = new AnnotationConfigApplicationContext(SpringShellApplication.class);
		ShellRunner runner = context.getBean(ShellRunner.class);
		runner.run(args);
	}

	@Command
	public void hi() {
		System.out.println("Hello world!");
	}

}
```

The `SystemShellRunner` provides basic shell functionalities using the standard Java Console. However, it does not support advanced features such as command history, tab completion, and rich text formatting. If you want to use the JLine-based shell which is more feature-rich, you need to explicitly define a `JLineShellRunner` bean in your configuration or use the Spring Boot starter that does this for you:

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.shell.core.command.annotation.Command;

@SpringBootApplication
public class SpringShellApplication {

	public static void main(String[] args) {
        // This will start the JLine-based interactive shell
		SpringApplication.run(SpringShellApplication.class, args);
	}

	@Command
	public void hi() {
		System.out.println("Hello world!");
	}

}
```

## Shell interactivity changes

Following the Unix philosophy of doing one thing at a time and dong it well, it does not make sense for a shell application to be interactive and non-interactive at the same time. In Spring Shell 4, you have to choose which mode to be in from the beginning.

By default, Spring Shell 4 applications are interactive. If you want to disable interactivity, you can do so by setting the `spring.shell.interactive.enabled` property to `false`.

In non-interactive mode, the application will execute the command provided as argument and then exit.

## Command interactivity changes

Related to the previous point, commands can no longer be marked as interactive or non-interactive. All commands are now available in both modes and are executed in the mode the shell was started in.

The `InteractionMode` enumeration is not used anymore and therefore has been removed.

## Command exception handling changes

In Spring Shell 3, the way to handle command exceptions was fragmented between different APIs:

- the `Command` interface is an empty marker interface (no obvious way on how exceptions are handled at this level)
- the `CommandExitCode` is (unnecessarily) an interface and does not define a way to get an exit code
- the `CommandHandlingResult` is where the exit code is defined, and this API can be used only through an additional interface `CommandExceptionResolver` which has no relation with `CommandExitCode` and which is poorly named (what is that mean to "resolve" an exception?)

The contract of these APIs and the relation between them was unclear and confusing.

Spring Shell 4 simplifies this part of the framework by introducing the `ExitStatus` API and changing the `Command` contract with a clearly defined `execute` method:

```java
@FunctionalInterface
public interface Command {

   /**
    * Execute the command within the given context.
    * @param commandContext the context of the command
    * @return the exit status of the command
    * @throws Exception if an error occurs during command execution
    */
   ExitStatus execute(CommandContext commandContext) throws Exception;

}
```

`ExitStatus` is a record that defines the exit code of a command as well as a description. By default, when a command throws an exception, that exception will be propagated up to the shell. This behaviour can be customized by providing an `ExitStatusExceptionMapper` that allows you to handle exceptions and map them to exit codes. Exception mappers can be specified programmatically through `Command.Builder#exitStatusExceptionMapper` or declaratively through `@Command(exitStatusExceptionMapper = "myExitStatusExceptionMapper")`.

`ExitStatusExceptionMapper` in v4 is the replacement of `CommandExceptionResolver` of v3:

```java
// v3
class CustomExceptionResolver implements CommandExceptionResolver {

	@Override
	public CommandHandlingResult resolve(Exception e) {
		// do something with the exception
		return CommandHandlingResult.of("EXECUTION_ERROR", -1);;
	}
}
```


```java
// v4
public class MyExitStatusExceptionMapper implements ExitStatusExceptionMapper {
	@Override
	public ExitStatus apply(Exception e) {
		// do something with the exception
		return ExitStatus.EXECUTION_ERROR;
	}
}
```

You can find more details about exception handling in v4 here: [Exception Handling](https://docs.spring.io/spring-shell/reference/commands/exception-handling.html).

> [!NOTE]
> In 3.x, a "command not found" message could be customized via a `CommandNotFoundMessageProvider` bean. This hook, as well as the `CommandNotFoundResultHandler` API, were intentionally removed as part of the 4.0 command programming model redesign.

## Command option arity changes

Spring Shell 3 provided the ability to handle multi-valued input only through options arity, but not for arguments. This is due to the lack of a way to specify multi-valued arguments. Typically, multi-valued input is designed with arguments, not options. For example, the `rm` command takes a list of files to remove as arguments (`rm file1 file2 file3`), not options(`rm --files file1 file2 file3`).

With the introduction of `@Argument` and `@Arguments` annotation in v4, it is now possible to specify multi-valued input with arguments arity. Here is an example:

```java
@Command(name = "real-part", description = "Calculate the real part of the product of two complex numbers",
		group = "math",
		help = "Calculate the real part of the product of two complex numbers. Example usage: real-part 1 2 3 4")
public double realPartOfComplexProduct(@Arguments(arity = 2) double[] realParts,
		@Arguments(arity = 2) double[] imaginaryParts) {
	return realParts[0] * realParts[1] - imaginaryParts[0] * imaginaryParts[1];
}
```

## Built-in commands changes

### Removal of the stacktrace command

The `stacktrace` command requires global mutable state to keep the stacktrace of the last command and there is no good place for this global state.

Similar to many popular CLI frameworks/tools, Spring Shell 4 introduce a [debug mode](https://docs.spring.io/spring-shell/reference/execution.html#debug-mode), which when enabled, prints the stack trace of the last command right away instead of the user asking for it right after. The idea is that you configure the shell in debug mode once (like for example running Maven with -X flag) and have the stack trace of every error, instead of you having to type `stacktrace` every time an error occurs.

### Removal of the completion command

The `completion` command was removed and the configuration of the completions is left to the users based on their preferred shell (`bash`, `zsh`, etc).

## Native support limitation

As of v4.0.0, the declarative annotation-based commands registration is not supported for native compilation with GraalVM, only the programmatic approach of defining commands is supported at this time. Please follow https://github.com/spring-projects/spring-shell/issues/1229 for any updates on this.

## API changes

- Deprecated APIs and annotations in v3 (namely legacy annotations `ShellComponent`, `ShellMethod`, etc) were removed
- All APIs under `org.springframework.shell` in the `spring-shell-core` module were moved under the `org.springframework.shell.core` package of the same module
- All APIs under `org.springframework.shell.standard` in the `spring-shell-standard` module were moved under the `org.springframework.shell.core` package of the `spring-shell-core` module
- All APIs under the `org.springframework.shell.table` in the `spring-shell-table` module were moved under the `org.springframework.shell.jline.tui.table` package of the `spring-shell-jline` module
- Commands that were defined in the `spring-shell-standard-commands` module were moved to the `spring-shell-core` module
- `EnumValueProvider` was renamed to `EnumCompletionProvider`
- `FileValueProvider` was renamed to `FileNameCompletionProvider`
- The following test APIs and annotations were removed: `ShellWriteSequence`, `ShellTypeExcludeFilter`, `SpringShellTestProperties`,  `@AutoConfigureShell`, `@AutoConfigureShellTestClient`