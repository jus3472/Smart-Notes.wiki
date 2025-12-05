# Checkpoint 3
---
- Rendered AI output using Markdown formatting
- Improved Login UI visibility
- Removed Markdown syntax for clean displays
- Unified Edit/Save button logic
- Created reusable helper functions
---
## 1. Implemented Markdown Converter

### Before
```swift
Text(note.content)
```

### After (Markdown Rendering)
```swift
if let attributed = try? AttributedString(markdown: note.content) {
    Text(attributed)
} else {
    Text(note.content)
}
```

### Improvement
- AI-generated Markdown is rendered as formatted text.
- Headings and lists are visually structured for better readability.

## 2. Adjusted Login UI


### Before
```swift
TextField("Email", text: $email)
```

### After (Markdown Rendering)
```swift
TextField("Email", text: $email)
    .foregroundColor(.black)
```

### Improvement
- Fixed unreadable text issues.
- Improved contrast and accessibility.


## 3. Implemented Markdown Stripping for Clear Display


### Before
```swift
Text(summary)
```

usage
```swift
## Title
- Item 1
- Item 2
```

### After (Helper Function)
```swift
func stripMarkdown(_ text: String) -> String {
    return text
        .replacingOccurrences(of: "**", with: "")
        .replacingOccurrences(of: "#", with: "")
        .replacingOccurrences(of: "-", with: "")
}
```
usage
```swift
Text(stripMarkdown(summary))
```

### Improvement
- Removed raw Markdown symbols from the UI.
- Displayed clean, readable content.

## 4. Refactored Edit / Save Button Logic

### Before (Duplicated Code)
```swift
if isEditing {
    Button("Save") { save() }
} else {
    Button("Edit") { isEditing = true }
}
```

### After (Unified Logic)
```swift
Button(isEditing ? "Save" : "Edit") {
    if isEditing { save() }
    isEditing.toggle()
}
```

### Improvement
- Simplified UI state handling.
- Reduced code duplication.

## 5. Added Helper Functions for Consistent Formatting


### Before
```swift
Text(note.title.trimmingCharacters(in: .whitespaces))
Text(note.content.trimmingCharacters(in: .whitespaces))
```

### After
```swift
extension String {
    func cleanText() -> String {
        trimmingCharacters(in: .whitespacesAndNewlines)
    }
}
```
### usage
```swift
Text(note.title.cleanText())
Text(note.content.cleanText())
``` 

### Improvement
- Centralized formatting logic.
- Improved maintainability and consistency.



