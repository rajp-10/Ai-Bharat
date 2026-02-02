# Requirements Document

## Introduction

ErrorMedic is a VS Code extension designed to help beginner developers understand cryptic programming error messages by providing AI-powered explanations in plain English. The extension monitors the integrated terminal for errors, captures relevant context, and displays beginner-friendly explanations with suggested fixes in a dedicated sidebar interface.

## Glossary

- **Extension**: The ErrorMedic VS Code extension
- **Terminal_Monitor**: Component that watches the integrated terminal for error patterns
- **Context_Capturer**: Component that extracts error messages and surrounding code
- **AI_Analyzer**: Component that sends data to LLM APIs for analysis
- **Sidebar_Interface**: Custom webview panel displaying error explanations and fixes
- **Error_Pattern**: Recognizable keywords indicating programming errors (Error, Exception, Traceback, Failed)
- **Code_Context**: The 20-30 lines of code surrounding the error location
- **LLM_API**: Large Language Model API service (GPT-4, Gemini, etc.)

## Requirements

### Requirement 1: Terminal Error Detection

**User Story:** As a beginner developer, I want the extension to automatically detect when errors occur in my terminal, so that I don't have to manually identify when something goes wrong.

#### Acceptance Criteria

1. WHEN an error pattern appears in the VS Code integrated terminal, THE Terminal_Monitor SHALL detect it within 500ms
2. WHEN multiple terminals are open, THE Terminal_Monitor SHALL monitor all active terminal instances
3. WHEN an error is detected, THE Extension SHALL display a "Diagnose with AI" button or notification
4. THE Terminal_Monitor SHALL recognize standard error patterns including "Error", "Exception", "Traceback", "Failed", "Segmentation Fault", and "NullPointerException"
5. WHEN the same error appears multiple times consecutively, THE Extension SHALL avoid duplicate notifications

### Requirement 2: Context Capture and Analysis

**User Story:** As a beginner developer, I want the extension to capture my error message along with the relevant code, so that the AI can provide context-aware explanations.

#### Acceptance Criteria

1. WHEN the "Diagnose with AI" button is clicked, THE Context_Capturer SHALL extract the complete error message from the terminal
2. WHEN capturing context, THE Context_Capturer SHALL identify the active file and extract 20-30 lines surrounding the error location
3. WHEN the error location cannot be determined, THE Context_Capturer SHALL capture the currently visible code in the active editor
4. THE AI_Analyzer SHALL send the captured data to the configured LLM_API with a structured prompt
5. WHEN API calls fail, THE Extension SHALL display an appropriate error message and retry mechanism

### Requirement 3: AI-Powered Error Explanation

**User Story:** As a beginner developer, I want to receive plain English explanations of my programming errors, so that I can understand what went wrong without needing advanced technical knowledge.

#### Acceptance Criteria

1. WHEN sending data to the LLM_API, THE AI_Analyzer SHALL request explanations in beginner-friendly language
2. THE AI_Analyzer SHALL ask the LLM to identify the exact line number causing the error
3. THE AI_Analyzer SHALL request a corrected code snippet from the LLM
4. WHEN the LLM response is received, THE Extension SHALL parse it into explanation, fix, and educational sections
5. THE AI_Analyzer SHALL handle API rate limits and provide appropriate user feedback

### Requirement 4: Sidebar Interface Display

**User Story:** As a beginner developer, I want to see error explanations in a dedicated sidebar panel, so that I can keep the information visible while working on my code.

#### Acceptance Criteria

1. WHEN an AI analysis is complete, THE Sidebar_Interface SHALL display the results in a custom webview panel
2. THE Sidebar_Interface SHALL show three distinct sections: "Explanation", "Fix", and "Why did this happen?"
3. WHEN displaying code snippets, THE Sidebar_Interface SHALL use syntax highlighting appropriate to the detected language
4. THE Sidebar_Interface SHALL allow users to copy code snippets with a single click
5. WHEN multiple errors are analyzed, THE Sidebar_Interface SHALL maintain a history of recent explanations

### Requirement 5: Configuration and API Management

**User Story:** As a developer, I want to configure my AI API settings, so that I can use my preferred LLM service and manage my API usage.

#### Acceptance Criteria

1. THE Extension SHALL provide VS Code settings for API key configuration
2. THE Extension SHALL support multiple LLM providers (GPT-4, Gemini) through configuration
3. WHEN no API key is configured, THE Extension SHALL display setup instructions
4. THE Extension SHALL validate API keys and provide feedback on configuration status
5. THE Extension SHALL allow users to disable automatic error detection through settings

### Requirement 6: Language Support Priority

**User Story:** As a beginner developer working with Python or Java, I want optimized error detection for these languages, so that I get the most accurate help for my coursework.

#### Acceptance Criteria

1. THE Terminal_Monitor SHALL prioritize detection of Python error patterns (Traceback, IndentationError, SyntaxError)
2. THE Terminal_Monitor SHALL prioritize detection of Java error patterns (Exception, Error, at java.)
3. WHEN sending context to the LLM, THE AI_Analyzer SHALL include language-specific information in the prompt
4. THE Extension SHALL provide enhanced error pattern recognition for Python and Java over other languages
5. WHEN the programming language cannot be determined, THE Extension SHALL still provide general error analysis

### Requirement 7: Performance and Resource Management

**User Story:** As a developer, I want the extension to run efficiently without impacting my VS Code performance, so that my development workflow remains smooth.

#### Acceptance Criteria

1. THE Terminal_Monitor SHALL use efficient text parsing to minimize CPU usage
2. THE Extension SHALL limit concurrent API calls to prevent resource exhaustion
3. WHEN the extension is disabled, THE Extension SHALL completely stop all monitoring activities
4. THE Extension SHALL cache recent API responses to avoid duplicate calls for identical errors
5. THE Extension SHALL provide memory usage optimization for long-running VS Code sessions