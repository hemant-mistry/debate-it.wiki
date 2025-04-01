# Technical Analysis Document: Integrating Text Debate Mode

## 1. Introduction

This document outlines the approach for integrating a new text-based debate mode into the existing voice-based debate application. The proposed solution uses design patterns to maintain code quality while extending functionality.

### 1.1 Current System Overview

The existing application allows users to conduct voice-based debates with features such as:
- Room creation and joining
- User ready status management
- Buzzer system for controlling speaking turns
- Voice transcript storage and analysis
- AI-based scoring of debates

### 1.2 Requirements for Text Debate Mode

The new text debate mode should allow users to:
- Choose between voice or text debate when creating a room
- Send text messages instead of voice transcripts
- Manage turns appropriately for a text-based format
- Use the same scoring and evaluation system as voice debates

## 2. Design Patterns and Architecture

The solution incorporates several design patterns to achieve a maintainable and extensible codebase:

### 2.1 Strategy Pattern

#### What is it?
The Strategy Pattern defines a family of algorithms, encapsulates each one, and makes them interchangeable. It lets the algorithm vary independently from clients that use it.

#### Why are we using it?
We need different behaviors for handling voice debates versus text debates. The Strategy Pattern allows us to:
1. Encapsulate the specific logic for each debate mode
2. Switch between implementations at runtime based on the room configuration
3. Add new debate modes in the future without modifying existing code

#### Implementation:
- `IDebateHandler` interface defines common operations for all debate modes
- `VoiceDebateHandler` implements voice-specific debate logic
- `TextDebateHandler` implements text-specific debate logic

### 2.2 Factory Pattern

#### What is it?
The Factory Pattern provides an interface for creating objects in a superclass, but allows subclasses to alter the type of objects that will be created.

#### Why are we using it?
The application needs to create the appropriate debate handler based on the room settings. The Factory Pattern:
1. Centralizes the creation logic for debate handlers
2. Abstracts the instantiation process from the client code
3. Makes it easier to add or modify debate handlers

#### Implementation:
- `DebateHandlerFactory` creates the appropriate handler based on the debate mode

### 2.3 Dependency Injection

#### What is it?
Dependency Injection is a technique where an object receives other objects it depends on instead of creating them internally.

#### Why are we using it?
The application has various components that need to work together. Dependency Injection:
1. Improves testability by allowing mock implementations
2. Reduces tight coupling between components
3. Makes the system more modular and easier to maintain

#### Implementation:
- Dependencies like Supabase client and debate handlers are injected into RoomHub
- Handlers receive clients and connection mapping via constructor injection

## 3. Detailed Implementation Guide

### 3.1 Define Debate Mode Enum

```csharp
public enum DebateMode
{
    Voice,
    Text
}
```

### 3.2 Extend Room Model

```csharp
public class Room
{
    // Existing properties
    public string RoomKey { get; set; }
    public string Topic { get; set; }
    
    // New property - default to voice for backward compatibility
    public DebateMode DebateMode { get; set; } = DebateMode.Voice;
}
```

### 3.3 Create Debate Handler Interface

```csharp
public interface IDebateHandler
{
    // Process a new debate contribution (voice transcript or text message)
    Task ProcessDebateEntry(string roomKey, string userEmail, string content);
    
    // Start a debate session
    Task StartDebate(string roomKey);
    
    // End a debate session
    Task EndDebate(string roomKey);
    
    // Check if the debate is complete and handle conclusion if needed
    Task CheckAndHandleGameOver(string roomKey);
}
```

### 3.4 Implement Voice Debate Handler

Extract existing voice debate logic from RoomHub:

```csharp
public class VoiceDebateHandler : IDebateHandler
{
    private readonly IHubCallerClients<IRoomClient> _clients;
    private readonly IGroupManager _groups;
    private readonly ConnectionMapping<string> _connections;
    private readonly ConcurrentDictionary<string, List<DebateEntry>> _debateRecords = new();
    private readonly ConcurrentDictionary<string, string> _roomSpeakers = new();
    private readonly ConcurrentDictionary<string, bool> _roomBuzzerState = new();
    private readonly GeminiService _geminiService;

    public VoiceDebateHandler(
        IHubCallerClients<IRoomClient> clients,
        IGroupManager groups,
        ConnectionMapping<string> connections,
        GeminiService geminiService)
    {
        _clients = clients;
        _groups = groups;
        _connections = connections;
        _geminiService = geminiService;
    }

    // Implement interface methods with existing voice debate logic
    // ...
}
```

### 3.5 Implement Text Debate Handler

```csharp
public class TextDebateHandler : IDebateHandler
{
    private readonly IHubCallerClients<IRoomClient> _clients;
    private readonly IGroupManager groups;
    private readonly ConnectionMapping<string> _connections;
    private readonly ConcurrentDictionary<string, List<TextDebateEntry>> _textDebateRecords = new();
    private readonly GeminiService _geminiService;

    public TextDebateHandler(
        IHubCallerClients<IRoomClient> clients,
        IGroupManager groups,
        ConnectionMapping<string> connections,
        GeminiService geminiService)
    {
        _clients = clients;
        _groups = groups;
        _connections = connections;
        _geminiService = geminiService;
    }

    public async Task StartDebate(string roomKey)
    {
        // Generate debate topic using the AI service
        var topic = await _geminiService.GenerateDebateTopic("text debate");
        
        // Send the topic to all clients in the room
        await _clients.Group(roomKey).SendDebateTopic(topic);
        
        // Initialize a new record for this room
        _textDebateRecords[roomKey] = new List<TextDebateEntry>();
        
        // Notify clients that the text debate has started
        await _clients.Group(roomKey).UpdateTextDebateStatus("Text debate started. Each participant can send up to 5 messages.");
    }

    public async Task ProcessDebateEntry(string roomKey, string userEmail, string message)
    {
        // Create a new entry
        var entry = new TextDebateEntry
        {
            RoomKey = roomKey,
            UserEmail = userEmail,
            Message = message,
            Timestamp = DateTime.UtcNow
        };
        
        // Store the message
        if (!_textDebateRecords.TryGetValue(roomKey, out var entries))
        {
            entries = new List<TextDebateEntry>();
            _textDebateRecords[roomKey] = entries;
        }
        
        entries.Add(entry);
        
        // Broadcast the message to all participants
        await _clients.Group(roomKey).ReceiveTextDebateMessage(userEmail, message, entry.Timestamp);
        
        // Calculate turns left for the user
        int turnsLeft = Math.Max(0, 5 - entries.Count(e => e.UserEmail == userEmail));
        
        // Create notification with updated debate entries
        var debates = entries.ToList();
        var notification = new Notification
        {
            UserEmail = userEmail,
            TurnsLeft = turnsLeft,
            DebateEntries = debates.Select(d => new DebateEntry 
            { 
                RoomKey = d.RoomKey, 
                UserEmail = d.UserEmail, 
                DebateTranscript = d.Message 
            }).ToList()
        };
        
        // Send notification to clients
        await _clients.Group(roomKey).SavedTranscript(notification);
        
        // Check if the debate is complete
        await CheckAndHandleGameOver(roomKey);
    }

    public async Task EndDebate(string roomKey)
    {
        await _clients.Group(roomKey).UpdateTextDebateStatus("Debate has ended.");
    }

    public async Task CheckAndHandleGameOver(string roomKey)
    {
        bool isGameOver = false;
        
        if (_textDebateRecords.TryGetValue(roomKey, out var entries))
        {
            // Group by user and check if any user has 5 or more entries
            var userCounts = entries.GroupBy(e => e.UserEmail)
                                   .Select(g => new { User = g.Key, Count = g.Count() });
            
            // Game is over when all users have sent 5 messages
            if (userCounts.All(u => u.Count >= 5))
            {
                isGameOver = true;
            }
        }
        
        if (isGameOver)
        {
            await HandleGameOver(roomKey);
        }
    }

    private async Task HandleGameOver(string roomKey)
    {
        List<GeminiInputFormat> inputFormats = new List<GeminiInputFormat>();
        
        if (_textDebateRecords.TryGetValue(roomKey, out var entries))
        {
            // Convert text entries to the format expected by Gemini
            foreach (var userEntries in entries.GroupBy(e => e.UserEmail))
            {
                inputFormats.Add(new GeminiInputFormat
                {
                    UserEmail = userEntries.Key,
                    Transcript = string.Join("\n", userEntries.Select(e => e.Message))
                });
            }
        }
        
        // Get AI evaluation
        string response = await _geminiService.AnalyzeDebate(inputFormats);
        
        // Send results to clients
        await _clients.Group(roomKey).SendDebateScores(response);
        
        // Clean up
        _textDebateRecords.TryRemove(roomKey, out _);
    }
}
```

### 3.6 Create Factory for Debate Handlers

```csharp
public class DebateHandlerFactory
{
    private readonly IServiceProvider _serviceProvider;

    public DebateHandlerFactory(IServiceProvider serviceProvider)
    {
        _serviceProvider = serviceProvider;
    }

    public IDebateHandler CreateHandler(DebateMode mode)
    {
        return mode switch
        {
            DebateMode.Voice => _serviceProvider.GetRequiredService<VoiceDebateHandler>(),
            DebateMode.Text => _serviceProvider.GetRequiredService<TextDebateHandler>(),
            _ => throw new ArgumentException($"Unsupported debate mode: {mode}")
        };
    }
}
```

### 3.7 Create Model for Text Messages

```csharp
public class TextDebateEntry
{
    public string RoomKey { get; set; }
    public string UserEmail { get; set; }
    public string Message { get; set; }
    public DateTime Timestamp { get; set; }
}
```

### 3.8 Update IRoomClient Interface

```csharp
public interface IRoomClient
{
    // Existing methods
    Task SendMessageToClient(string message);
    Task SendUpdatedUserList(List<PlayerInfo> users);
    Task SendAllPlayersReady(bool isReady);
    Task SendDebateTopic(string topic);
    Task SendRelayMessage(string userEmail);
    Task SpeakerFinished(string message);
    Task SavedTranscript(Notification notification);
    Task SendDebateScores(string response);
    
    // New methods for text debate mode
    Task ReceiveTextDebateMessage(string userEmail, string message, DateTime timestamp);
    Task UpdateTextDebateStatus(string status);
}
```

### 3.9 Extract AI Service

```csharp
public class GeminiService
{
    private readonly string _apiKey;

    public GeminiService(IConfiguration configuration)
    {
        _apiKey = Environment.GetEnvironmentVariable("GEMINI_API_KEY");
    }

    public async Task<string> GenerateDebateTopic(string topic)
    {
        // Extracted from existing code
        // ...
    }

    public async Task<string> AnalyzeDebate(List<GeminiInputFormat> debates)
    {
        // Extracted from existing code
        // ...
    }
}
```

### 3.10 Update RoomHub

```csharp
public class RoomHub : Hub<IRoomClient>
{
    private readonly static ConnectionMapping<string> _connections = new ConnectionMapping<string>();
    private readonly Supabase.Client _supabaseClient;
    private readonly DebateHandlerFactory _handlerFactory;
    private readonly GeminiService _geminiService;
    
    // Track the active handler for each room
    private static readonly ConcurrentDictionary<string, IDebateHandler> _roomHandlers = new();

    public RoomHub(
        Supabase.Client supabaseClient,
        DebateHandlerFactory handlerFactory,
        GeminiService geminiService)
    {
        _supabaseClient = supabaseClient ?? throw new ArgumentNullException(nameof(supabaseClient));
        _handlerFactory = handlerFactory ?? throw new ArgumentNullException(nameof(handlerFactory));
        _geminiService = geminiService ?? throw new ArgumentNullException(nameof(geminiService));
    }

    // Common room methods remain mostly unchanged
    // ...

    // Modified to use the strategy pattern
    public async Task StartGame(string roomKey)
    {
        // Get room details from database
        var room = await _supabaseClient.From<Room>()
            .Where(x => x.RoomKey == roomKey)
            .Single();

        // Create the appropriate handler based on room mode
        var handler = _handlerFactory.CreateHandler(room.DebateMode);
        _roomHandlers[roomKey] = handler;

        // Start the debate with the handler
        await handler.StartDebate(roomKey);
    }

    // New method for text debates
    public async Task SendDebateMessage(string roomKey, string userEmail, string message)
    {
        // Get or create handler for this room
        if (!_roomHandlers.TryGetValue(roomKey, out var handler))
        {
            var room = await _supabaseClient.From<Room>()
                .Where(x => x.RoomKey == roomKey)
                .Single();
                
            handler = _handlerFactory.CreateHandler(room.DebateMode);
            _roomHandlers[roomKey] = handler;
        }
        
        // Process the message using the appropriate handler
        await handler.ProcessDebateEntry(roomKey, userEmail, message);
    }

    // Modified to use the strategy pattern
    public async Task ReceiveSpeechTranscript(string roomKey, string userEmail, string debateTranscript)
    {
        // Get or create handler for this room
        if (!_roomHandlers.TryGetValue(roomKey, out var handler))
        {
            var room = await _supabaseClient.From<Room>()
                .Where(x => x.RoomKey == roomKey)
                .Single();
                
            handler = _handlerFactory.CreateHandler(room.DebateMode);
            _roomHandlers[roomKey] = handler;
        }
        
        // Process the transcript using the appropriate handler
        await handler.ProcessDebateEntry(roomKey, userEmail, debateTranscript);
    }

    // Voice-specific methods delegated to the voice handler
    public async Task BuzzerHit(string roomKey, string userEmail)
    {
        if (_roomHandlers.TryGetValue(roomKey, out var handler) && handler is VoiceDebateHandler voiceHandler)
        {
            await voiceHandler.BuzzerHit(roomKey, userEmail);
        }
    }

    public async Task FinishSpeaking(string roomKey)
    {
        if (_roomHandlers.TryGetValue(roomKey, out var handler) && handler is VoiceDebateHandler voiceHandler)
        {
            await voiceHandler.FinishSpeaking(roomKey);
        }
    }
}
```

### 3.11 Register Services in Startup

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // Existing services
    services.AddSignalR();
    services.AddSingleton<Supabase.Client>(_ => new Supabase.Client(
        Environment.GetEnvironmentVariable("SUPABASE_URL"),
        Environment.GetEnvironmentVariable("SUPABASE_KEY")
    ));
    
    // New services
    services.AddSingleton<ConnectionMapping<string>>();
    services.AddSingleton<GeminiService>();
    services.AddScoped<VoiceDebateHandler>();
    services.AddScoped<TextDebateHandler>();
    services.AddScoped<DebateHandlerFactory>();
}
```

## 4. Client-Side Considerations

The client application will need to be updated to:

1. Allow selecting debate mode when creating a room
2. Show different UI components based on the debate mode:
   - Voice mode: Show microphone controls, buzzer buttons
   - Text mode: Show text input field, message list

3. Handle new SignalR methods:
   - `ReceiveTextDebateMessage`
   - `UpdateTextDebateStatus`

## 5. Testing Strategy

### 5.1 Unit Tests

- Test each debate handler independently
- Test the factory creates the correct handler type
- Test turn management logic for both modes

### 5.2 Integration Tests

- Test the full flow from room creation to debate conclusion
- Test transitions between different debate stages

### 5.3 UI Tests

- Test UI rendering for both debate modes
- Test user interactions specific to each mode

## 6. Deployment Considerations

### 6.1 Database Changes

- Add DebateMode column to Rooms table
- Create migration script to set default value for existing rooms

### 6.2 Rollout Strategy

- Deploy database changes first
- Deploy backend changes with both handlers
- Deploy UI changes to support text debates

## 7. Benefits of This Approach

### 7.1 Maintainability

- Each debate mode is encapsulated in its own class
- Common functionality is defined in the interface
- Changes to one mode don't affect the other

### 7.2 Extensibility

- New debate modes can be added by implementing IDebateHandler
- Factory pattern makes it easy to select the appropriate handler
- Core SignalR hub remains focused on connection management

### 7.3 Testability

- Components can be tested in isolation
- Dependencies are injected, allowing for mocking
- Clear separation of concerns makes unit testing easier

## 8. Conclusion

This technical analysis document outlines a structured approach to adding a text debate mode to the existing application. By using the Strategy Pattern and Factory Pattern, we create a maintainable and extensible solution that minimizes changes to existing code while enabling new functionality.

The implementation provides a clear path forward for developers to add the text debate feature while maintaining the clean architecture of the application.