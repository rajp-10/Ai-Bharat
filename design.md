# Design Document: ErrorMedic VS Code Extension

## Overview

ErrorMedic is a VS Code extension that bridges the gap between cryptic programming errors and beginner-friendly explanations. The extension operates as a background service that monitors terminal output, detects error patterns, and provides AI-powered explanations through a dedicated sidebar interface.

The architecture follows a modular design with clear separation of concerns: terminal monitoring, context capture, AI integration, and user interface presentation. This design enables easy testing, maintenance, and future extensibility while keeping the extension lightweight and performant.

## Architecture

The extension follows a layered architecture pattern with the following components:

```mermaid
graph TB
    A[VS Code Extension Host] --> B[ErrorMedic Extension]
    B --> C[Terminal Monitor]
    B --> D[Context Capturer]
    B --> E[AI Analyzer]
    B --> F[Sidebar Interface]
    
    C --> G[Terminal API]
    D --> H[Editor API]
    E --> I[LLM API Services]
    F --> J[Webview API]
    
    K[Configuration Manager] --> B
    L[Error Pattern Registry] --> C
    M[Response Cache] --> E
```

**Core Architectural Principles:**
- **Event-driven**: Components communicate through VS Code's event system
- **Modular**: Each component has a single responsibility
- **Configurable**: User preferences drive behavior
- **Extensible**: New error patterns and LLM providers can be added easily
- **Performant**: Minimal resource usage through efficient parsing and caching

## Components and Interfaces

### Terminal Monitor Component

**Responsibility**: Continuously monitor VS Code integrated terminals for error patterns.

**Key Interfaces**:
```typescript
interface ITerminalMonitor {
  startMonitoring(): void;
  stopMonitoring(): void;
  onErrorDetected: Event<ErrorDetectionEvent>;
}

interface ErrorDetectionEvent {
  terminalId: string;
  errorText: string;
  timestamp: Date;
  language?: string;
}
```

**Implementation Details**:
- Uses VS Code's `onDidWriteTerminalData` event to capture terminal output
- Implements efficient string matching using regex patterns for error detection
- Maintains a sliding window buffer to capture multi-line error messages
- Debounces duplicate error notifications within a 2-second window

### Context Capturer Component

**Responsibility**: Extract relevant code context and error details when analysis is requested.

**Key Interfaces**:
```typescript
interface IContextCapturer {
  captureContext(errorEvent: ErrorDetectionEvent): Promise<ErrorContext>;
}

interface ErrorContext {
  errorMessage: string;
  codeSnippet: string;
  fileName: string;
  lineNumber?: number;
  language: string;
  stackTrace?: string;
}
```

**Implementation Details**:
- Parses error messages to extract file paths and line numbers
- Uses VS Code's TextDocument API to retrieve code context
- Implements language-specific parsing for Python tracebacks and Java stack traces
- Falls back to current editor content when error location cannot be determined

### AI Analyzer Component

**Responsibility**: Interface with LLM APIs to generate beginner-friendly error explanations.

**Key Interfaces**:
```typescript
interface IAIAnalyzer {
  analyzeError(context: ErrorContext): Promise<ErrorAnalysis>;
  validateApiKey(provider: string, apiKey: string): Promise<boolean>;
}

interface ErrorAnalysis {
  explanation: string;
  suggestedFix: string;
  educationalContent: string;
  confidence: number;
}
```

**Implementation Details**:
- Supports multiple LLM providers through a strategy pattern
- Implements request/response caching to reduce API calls
- Uses structured prompts optimized for beginner-friendly explanations
- Handles rate limiting and API errors gracefully

### Sidebar Interface Component

**Responsibility**: Display error analyses in a user-friendly webview panel.

**Key Interfaces**:
```typescript
interface ISidebarInterface {
  showAnalysis(analysis: ErrorAnalysis, context: ErrorContext): void;
  addToHistory(analysis: ErrorAnalysis): void;
  clearHistory(): void;
}
```

**Implementation Details**:
- Uses VS Code's Webview API with HTML/CSS/JavaScript
- Implements syntax highlighting using Prism.js
- Provides copy-to-clipboard functionality for code snippets
- Maintains a history of recent analyses with search capability

### Configuration Manager Component

**Responsibility**: Manage user settings and API configurations.

**Key Interfaces**:
```typescript
interface IConfigurationManager {
  getApiKey(provider: string): string | undefined;
  getLLMProvider(): string;
  isAutoDetectionEnabled(): boolean;
  getErrorPatterns(): string[];
}
```

## Data Models

### Error Pattern Registry

```typescript
interface ErrorPattern {
  id: string;
  language: string;
  pattern: RegExp;
  priority: number;
  extractors: {
    message: (match: RegExpMatchArray) => string;
    location?: (match: RegExpMatchArray) => { file: string; line: number };
  };
}
```

**Built-in Patterns**:
- Python: Traceback patterns, SyntaxError, IndentationError
- Java: Exception stack traces, compilation errors
- JavaScript: Runtime errors, syntax errors
- C++: Compilation errors, segmentation faults
- General: Generic "Error" and "Failed" patterns

### LLM Provider Configuration

```typescript
interface LLMProvider {
  id: string;
  name: string;
  apiEndpoint: string;
  requestFormatter: (context: ErrorContext) => any;
  responseParser: (response: any) => ErrorAnalysis;
  rateLimits: {
    requestsPerMinute: number;
    tokensPerRequest: number;
  };
}
```

### Cache Entry Model

```typescript
interface CacheEntry {
  key: string; // Hash of error context
  analysis: ErrorAnalysis;
  timestamp: Date;
  expiresAt: Date;
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all acceptance criteria, I identified several areas where properties can be consolidated:
- Pattern detection properties (1.1, 1.4, 6.1, 6.2) can be combined into comprehensive pattern recognition properties
- Context capture properties (2.1, 2.2, 2.3) can be unified into context extraction properties  
- UI display properties (4.1, 4.2, 4.3) can be combined into comprehensive display properties
- Configuration properties (5.1, 5.2, 5.3, 5.4, 5.5) can be consolidated into configuration management properties

### Core Properties

**Property 1: Error Pattern Detection Completeness**
*For any* terminal output containing standard error patterns (Error, Exception, Traceback, Failed, Segmentation Fault, NullPointerException), the Terminal_Monitor should detect and trigger appropriate notifications within the specified time limit
**Validates: Requirements 1.1, 1.4**

**Property 2: Multi-Terminal Monitoring Coverage**
*For any* set of active VS Code terminal instances, the Terminal_Monitor should monitor all terminals simultaneously and detect errors in any of them
**Validates: Requirements 1.2**

**Property 3: Error Detection UI Response**
*For any* detected error event, the Extension should display the appropriate UI element (button or notification) to allow user interaction
**Validates: Requirements 1.3**

**Property 4: Duplicate Error Prevention**
*For any* sequence of identical error messages appearing consecutively, the Extension should generate only one notification regardless of repetition count
**Validates: Requirements 1.5**

**Property 5: Complete Error Message Extraction**
*For any* error detected in terminal output, the Context_Capturer should extract the full error message without truncation or corruption
**Validates: Requirements 2.1**

**Property 6: Context Capture Accuracy**
*For any* error with determinable location, the Context_Capturer should extract exactly 20-30 lines of code surrounding the error location from the correct file
**Validates: Requirements 2.2**

**Property 7: Context Capture Fallback**
*For any* error where location cannot be determined, the Context_Capturer should capture the currently visible code from the active editor
**Validates: Requirements 2.3**

**Property 8: API Integration Data Integrity**
*For any* captured error context, the AI_Analyzer should send complete and properly formatted data to the configured LLM API
**Validates: Requirements 2.4**

**Property 9: API Error Handling**
*For any* API call failure, the Extension should display appropriate error messages and provide retry mechanisms without crashing
**Validates: Requirements 2.5**

**Property 10: Beginner-Friendly Prompt Construction**
*For any* error analysis request, the AI_Analyzer should construct prompts that explicitly request beginner-friendly explanations, line number identification, and corrected code snippets
**Validates: Requirements 3.1, 3.2, 3.3**

**Property 11: Response Parsing Completeness**
*For any* valid LLM response, the Extension should successfully parse it into explanation, fix, and educational sections
**Validates: Requirements 3.4**

**Property 12: Rate Limiting Compliance**
*For any* sequence of API requests, the AI_Analyzer should respect configured rate limits and provide appropriate user feedback when limits are reached
**Validates: Requirements 3.5**

**Property 13: Sidebar Display Completeness**
*For any* completed error analysis, the Sidebar_Interface should display all three required sections (Explanation, Fix, Why did this happen?) in the webview panel
**Validates: Requirements 4.1, 4.2**

**Property 14: Syntax Highlighting Accuracy**
*For any* code snippet displayed in the sidebar, the syntax highlighting should match the detected programming language
**Validates: Requirements 4.3**

**Property 15: Copy Functionality**
*For any* code snippet displayed in the sidebar, users should be able to copy it to clipboard with a single click
**Validates: Requirements 4.4**

**Property 16: Analysis History Management**
*For any* sequence of error analyses, the Sidebar_Interface should maintain a searchable history of all recent explanations
**Validates: Requirements 4.5**

**Property 17: Configuration Management Completeness**
*For any* supported configuration option (API keys, LLM providers, auto-detection settings), the Extension should provide appropriate VS Code settings and validation
**Validates: Requirements 5.1, 5.2, 5.4, 5.5**

**Property 18: Setup Guidance**
*For any* state where no API key is configured, the Extension should display clear setup instructions to guide users
**Validates: Requirements 5.3**

**Property 19: Language Priority Detection**
*For any* error output, Python and Java error patterns should be detected with higher priority and accuracy than other language patterns
**Validates: Requirements 6.1, 6.2, 6.4**

**Property 20: Language-Specific Prompt Enhancement**
*For any* error analysis request, the AI_Analyzer should include detected language information in the prompt to improve analysis quality
**Validates: Requirements 6.3**

**Property 21: Language-Agnostic Fallback**
*For any* error where programming language cannot be determined, the Extension should still provide general error analysis
**Validates: Requirements 6.5**

**Property 22: Concurrency Control**
*For any* set of simultaneous error analysis requests, the Extension should limit concurrent API calls to prevent resource exhaustion
**Validates: Requirements 7.2**

**Property 23: Extension Lifecycle Management**
*For any* extension disable event, all monitoring activities should completely stop and resources should be cleaned up
**Validates: Requirements 7.3**

**Property 24: Response Caching Efficiency**
*For any* identical error context appearing multiple times, the Extension should use cached responses instead of making duplicate API calls
**Validates: Requirements 7.4**

## Error Handling

The extension implements comprehensive error handling across all components:

### Terminal Monitor Error Handling
- **Terminal Access Failures**: Gracefully handle cases where terminal access is denied or unavailable
- **Pattern Matching Errors**: Continue monitoring even if individual pattern matches fail
- **Event Listener Failures**: Implement retry logic for VS Code API event registration

### Context Capture Error Handling  
- **File Access Errors**: Provide fallback context when target files cannot be read
- **Parse Failures**: Continue with available context when error location parsing fails
- **Editor State Errors**: Handle cases where no active editor is available

### AI Analyzer Error Handling
- **API Connectivity**: Implement exponential backoff retry for network failures
- **Authentication Errors**: Provide clear feedback for invalid API keys
- **Rate Limiting**: Queue requests and inform users of delays
- **Response Parsing**: Handle malformed or unexpected API responses gracefully

### Sidebar Interface Error Handling
- **Webview Failures**: Provide fallback text display when webview cannot load
- **Rendering Errors**: Continue displaying available content when syntax highlighting fails
- **History Corruption**: Implement history recovery and cleanup mechanisms

## Testing Strategy

The ErrorMedic extension requires a dual testing approach combining unit tests for specific scenarios and property-based tests for comprehensive coverage.

### Unit Testing Focus
Unit tests should concentrate on:
- **Integration Points**: VS Code API interactions and event handling
- **Edge Cases**: Malformed error messages, empty files, network timeouts
- **Error Conditions**: API failures, invalid configurations, missing permissions
- **Specific Examples**: Known error patterns from Python, Java, and other languages

### Property-Based Testing Focus
Property tests should verify universal behaviors:
- **Pattern Recognition**: All error patterns are detected across various input formats
- **Context Extraction**: Code context is accurately captured for any valid error location
- **API Integration**: Data integrity is maintained across all API interactions
- **UI Consistency**: All analyses are displayed with required sections and formatting
- **Configuration Validation**: All settings combinations work correctly

### Testing Configuration
- **Property Test Iterations**: Minimum 100 iterations per property test
- **Test Tagging**: Each property test references its design document property
- **Tag Format**: **Feature: error-medic, Property {number}: {property_text}**
- **Mock Strategy**: Mock VS Code APIs and LLM services for isolated testing
- **Integration Testing**: Test with real VS Code extension host for end-to-end validation

### Test Data Generation
- **Error Message Generators**: Create realistic error messages for Python, Java, JavaScript, C++
- **Code Context Generators**: Generate valid code snippets with intentional errors
- **API Response Generators**: Create varied LLM responses for parsing tests
- **Configuration Generators**: Test all valid combinations of extension settings

The testing strategy ensures both correctness of individual components and proper integration across the entire extension architecture.