## Overview

Component paginators are a new paginator type written from scratch with customization and flexibility in mind.
They exclusively use interactions and components for navigation and have native support for components V2.

One of the most significant changes from traditional paginators is that components are now fully decoupled from the paginator.
The page factory now has complete control over which components are displayed in the message while still allowing the paginator to loosely own or manage the navigation buttons.

Component paginators were created in response to the growing need for more complex pagination systems, such as nested or 2D pages, or switching between sets of pages using select menus. These systems could not be created with regular paginators without custom classes or hacky workarounds due to fundamental design issues.

Another reason for creating component paginators is that regular paginators aren't compatible with components V2 at all.

Fergun.Interactive provides a default implementation of the component paginator (`ComponentPaginator`, which is created using `ComponentPaginatorBuilder`).

## Usage

> [!IMPORTANT]
> Using component paginators require extension methods found on the `Fergun.Interactive.Extensions` namespace (should be added automatically if you use an IDE).

### Simple paginator

Here's an example of a component paginator that displays a simple embed, explaining (in comments) the differences from regular paginators:
```c#
using Fergun.Interactive;
using Fergun.Interactive.Extensions;
using Fergun.Interactive.Pagination;

[SlashCommand("send", "Sends a simple paginator.")]
public async Task SendPaginatorAsync()
{
    // The builder methods are now extension methods, residing on the Fergun.Interactive.Extensions namespace
    var paginator = new ComponentPaginatorBuilder()
        .AddUser(Context.User) 
        .WithPageFactory(GeneratePage)
        .WithPageCount(10) // Now takes a page count instead of max. page index
        .Build();

await _interactive.SendPaginatorAsync(paginator, Context.Interaction, TimeSpan.FromMinutes(10));

// The factory method now takes the built paginator as an argument
// You can use the CurrentPageIndex property to retrieve the page index
IPage GeneratePage(IComponentPaginator p) 
{
    var components = new ComponentBuilder()
        .AddPaginatorButtons(p) // Extension method that adds the standard navigation buttons, mimicking the behavior from regular paginators
        .Build();

    return new PageBuilder()
        .WithDescription($"This is page {p.CurrentPageIndex + 1}.")
        .WithColor(Color.Blue)
        .WithPaginatorFooter(p) // Adds the standard paginator footer through an extension method
        .WithComponents(components)
        .Build();
}
```

Component paginators require more manual handling, but that makes them much more powerful than regular paginators.

They always use a page factory too, by design.

## Handling component interactions and storing state

Component paginators now allow you to store arbitrary state. This is useful for storing data that needs to be retrieved elsewhere, such as component interaction commands.

Along with the ability to render a page through `IComponentPaginator.RenderAsync`, this allows you to modify messages to contain pages that aren't triggered by the standard navigation buttons. It also allows for complex pagination systems in a clean way.

The following example command demonstrates these new features:
```c#
[SlashCommand("wikipedia", "Sends a paginator that allows switching over a set of pages.")]
public async Task WikipediaAsync()
{
    string[] description =
    [
        "In computing, just-in-time (JIT) compilation (also dynamic translation or run-time compilations) is compilation (of computer code) during execution of a program (at run time) rather than before execution.",
        "This may consist of source code translation but is more commonly bytecode translation to machine code, which is then executed directly."
    ];

    string[] history =
    [
        "The earliest published JIT compiler is generally attributed to work on LISP by John McCarthy in 1960.",
        "Smalltalk (c. 1983) pioneered new aspects of JIT compilations. For example, translation to machine code was done on demand, and the result was cached for later use.",
        "Sun's Self language improved these techniques extensively and was at one point the fastest Smalltalk system in the world, achieving up to half the speed of optimized C but with a fully object-oriented language.",
        """
        Self was abandoned by Sun, but the research went into the Java language. The term "Just-in-time compilation" was borrowed from the manufacturing term "Just in time" and popularized by Java, with James Gosling using the term from 1993.
        Currently JITing is used by most implementations of the Java Virtual Machine, as HotSpot builds on, and extensively uses, this research base.
        """
    ];

    string[] design =
    [
        """
        In a bytecode-compiled system, source code is translated to an intermediate representation known as bytecode. Bytecode is not the machine code for any particular computer, and may be portable among computer architectures.
        The bytecode may then be interpreted by, or run on a virtual machine. The JIT compiler reads the bytecodes in many sections (or in full, rarely) and compiles them dynamically into machine code so the program can run faster.
        """,
        """
        By contrast, a traditional interpreted virtual machine will simply interpret the bytecode, generally with much lower performance. Some interpreters even interpret source code, without the step of first compiling to bytecode, with even worse performance.
        Statically-compiled code or native code is compiled prior to deployment. A dynamic compilation environment is one in which the compiler can be used during execution.
        """
    ];

    var sections = new Dictionary<string, string[]>
    {
        ["Description"] = description,
        ["History"] = history,
        ["Design"] = design
    };

    var state = new WikipediaState(sections, sections.Keys.First());

    var paginator = new ComponentPaginatorBuilder()
        .WithUsers(Context.User)
        .WithPageCount(state.Sections[state.CurrentSectionName].Length)
        .WithUserState(state) // Attach the state into the paginator so we can retrieve it elsewhere
        .WithPageFactory(GeneratePage)
        .WithActionOnCancellation(ActionOnStop.DeleteMessage)
        .WithActionOnTimeout(ActionOnStop.DisableInput)
        .Build();

    await _interactive.SendPaginatorAsync(paginator, Context.Interaction, TimeSpan.FromMinutes(10));

    IPage GeneratePage(IComponentPaginator p)
    {
        // Create the select menu options from the dictionary keys
        var options = state.Sections.Keys
            .Select(x => new SelectMenuOptionBuilder(x, x, isDefault: x == state.CurrentSectionName))
            .ToList();
    
        var components = new ComponentBuilder()
            .WithSelectMenu("paginator-select-section", options, disabled: p.ShouldDisable()) // Interactions targeting this select menu will be handled on SelectSectionAsync
            .AddPreviousButton(p, style: ButtonStyle.Secondary) // Add navigation buttons managed by the paginator
            .AddNextButton(p, style: ButtonStyle.Secondary)
            .AddStopButton(p)
            .Build();

        var section = state.Sections[state.CurrentSectionName];

        return new PageBuilder()
            .WithTitle("Just-in-time compilation")
            .WithDescription(section[p.CurrentPageIndex])
            .WithFooter($"Info by Wikipedia | Page {p.CurrentPageIndex + 1} of {p.PageCount}")
            .WithColor(Color.Blue)
            .WithComponents(components)
            .Build();
    }
}

// This method handles the select menu from the paginator and stores the new section name in the attached state
// It also sets the page count, current page index, and renders the page
[ComponentInteraction("paginator-select-section", ignoreGroupNames: true)]
public async Task SelectSectionAsync(string sectionName)
{
    var interaction = (IComponentInteraction)Context.Interaction;

    // RenderPageAsync bypasses the user check, so we need to call CanInteract here
    if (!_interactive.TryGetComponentPaginator(interaction.Message, out var paginator) || !paginator.CanInteract(interaction.User))
    {
        await DeferAsync();
        return;
    }

    var state = paginator.GetUserState<WikipediaState>(); // Extension method that gets the user state from the paginator as WikipediaState

    state.CurrentSectionName = sectionName;
    paginator.SetPage(0); // Reset the page index to 0
    paginator.PageCount = state.Sections[sectionName].Length; // Set the new page count

    await paginator.RenderPageAsync(interaction); // Render the current page of the paginator, this will call the GeneratePage method
}

public class WikipediaState
{
    public WikipediaState(Dictionary<string, string[]> sections, string currentSectionName)
    {
        Sections = sections;
        CurrentSectionName = currentSectionName;
    }

    public Dictionary<string, string[]> Sections { get; }

    public string CurrentSectionName { get; set; }
}
```