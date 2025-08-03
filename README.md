# DSPy Chain of Thought Learning Repository

A comprehensive learning repository for understanding DSPy (Declarative Self-improving Language Programs) with practical examples and hands-on exercises.

## Overview

This repository contains educational materials for learning DSPy, a framework for algorithmically optimizing language model prompts and weights. The content focuses on implementing Chain of Thought reasoning and building custom modules.

## Repository Structure

```
dspy-chain-of-thought/
├── Lesson_2.ipynb           # Main lesson on DSPy Signatures and Modules
├── Lab_guess_celebrety.ipynb # Practical lab exercise
└── README.md               # This documentation
```

## What You'll Learn

### Core DSPy Concepts

1. **Signatures**: Define input-output specifications for language model tasks
2. **Modules**: Create reusable components that interact with language models
3. **Chain of Thought**: Implement reasoning patterns for complex tasks
4. **Program Management**: Save, load, and manage DSPy programs

### Practical Applications

- Sentiment classification with custom signatures
- Interactive celebrity guessing game
- Chain of thought reasoning implementation
- Program persistence and loading

## Getting Started

### Prerequisites

- Python 3.8+
- OpenAI API key
- Required packages (see installation section)

### Installation

1. Clone this repository:
```bash
git clone <repository-url>
cd dspy-chain-of-thought
```

2. Install required packages:
```bash
pip install dspy openai python-dotenv
```

3. Set up your OpenAI API key:
```bash
export OPENAI_API_KEY="your-api-key-here"
```

## Lesson Breakdown

### Lesson 2: DSPy Programming - Signatures and Modules

**File**: `Lesson_2.ipynb`

#### Part 1: Basic Setup and Configuration
- Environment setup with API keys
- DSPy configuration with OpenAI models
- Language model selection (GPT-4o-mini vs GPT-4o)

#### Part 2: Building a Sentiment Classifier
Learn to create custom signatures for sentiment analysis:

```python
class SentimentClassifier(dspy.Signature):
    """Classify the sentiment of a text."""
    text: str = dspy.InputField(desc="input text to classify sentiment")
    sentiment: int = dspy.OutputField(
        desc="sentiment, the higher the more positive", ge=0, le=10
    )
```

**Key Concepts Covered**:
- Input and output field definitions
- Field descriptions and constraints
- Using `dspy.Predict` for basic predictions
- Using `dspy.ChainOfThought` for reasoning

#### Part 3: Prompt Inspection and Debugging
- Understanding generated prompts with `dspy.inspect_history()`
- Comparing different module behaviors
- Working with JSON adapters

#### Part 4: Custom Module Development
Build a complete celebrity guessing game with:

**Components**:
- `QuestionGenerator`: Creates strategic yes/no questions
- `Reflection`: Analyzes the guessing process
- `CelebrityGuess`: Main game module orchestrating the interaction

**Features**:
- Interactive question-answer loop
- Intelligent question generation avoiding repetition
- Post-game reflection and analysis
- Maximum attempt limits

#### Part 5: Program Persistence
- Saving DSPy programs to JSON format
- Loading saved programs
- Directory-based program storage
- Program state management

### Lab Exercise: Celebrity Guessing Game

**File**: `Lab_guess_celebrety.ipynb`

A hands-on implementation of an AI-powered celebrity guessing game that demonstrates:

- Complex signature design
- Multi-turn conversation handling
- Chain of thought reasoning
- Interactive user input processing
- Reflection and learning mechanisms

## Key DSPy Features Demonstrated

### 1. Signatures
Define the interface between your program and the language model:
- Input fields with descriptions
- Output fields with constraints
- Type annotations for better behavior

### 2. Modules
Reusable components that encapsulate logic:
- `dspy.Predict`: Basic prediction module
- `dspy.ChainOfThought`: Adds reasoning steps
- Custom modules inheriting from `dspy.Module`

### 3. Chain of Thought
Enables step-by-step reasoning:
- Breaks down complex problems
- Provides transparent reasoning process
- Improves accuracy for complex tasks

### 4. Program Management
- Save programs for reuse
- Load pre-trained modules
- Maintain program state across sessions

## Understanding the Code Structure

### Signature Definition Pattern
```python
class TaskSignature(dspy.Signature):
    """Clear description of what the task does."""
    input_field: type = dspy.InputField(desc="description")
    output_field: type = dspy.OutputField(desc="description", constraints)
```

### Module Implementation Pattern
```python
class CustomModule(dspy.Module):
    def __init__(self):
        super().__init__()
        self.predictor = dspy.ChainOfThought(TaskSignature)
    
    def forward(self, inputs):
        return self.predictor(inputs)
```

### Chain of Thought Usage
```python
# Basic prediction
predict = dspy.Predict(Signature)

# With reasoning
cot = dspy.ChainOfThought(Signature)
```

## Best Practices Demonstrated

1. **Clear Documentation**: Every signature includes descriptive docstrings
2. **Field Descriptions**: All input/output fields have clear descriptions
3. **Type Safety**: Proper type annotations throughout
4. **Error Handling**: Input validation and user interaction management
5. **Modular Design**: Separation of concerns in module structure
6. **State Management**: Proper handling of conversation state

## Advanced Features

### Custom Input Validation
The celebrity guessing game includes custom input validation:
```python
def ask(prompt, valid_responses=("y", "n")):
    while True:
        response = input(f"{prompt} ({'/'.join(valid_responses)}): ").strip().lower()
        if response in valid_responses:
            return response
        print(f"Please enter one of: {', '.join(valid_responses)}")
```

### Reflection Mechanisms
Post-task analysis for continuous improvement:
- Analysis of question strategies
- Identification of successful patterns
- Suggestions for improvement

## Running the Examples

### Sentiment Classifier
```python
import dspy
dspy.settings.configure(lm=dspy.LM("openai/gpt-4o-mini"))

# Create and use classifier
classifier = dspy.ChainOfThought(SentimentClassifier)
result = classifier(text="I am feeling pretty happy!")
print(f"Sentiment score: {result.sentiment}")
```

### Celebrity Guessing Game
```python
game = CelebrityGuess()
game()  # Start interactive game
```

## Learning Path Recommendations

1. **Start with Lesson 2**: Understand basic DSPy concepts
2. **Practice with Examples**: Run the sentiment classifier
3. **Build Custom Modules**: Modify the celebrity guessing game
4. **Experiment with Signatures**: Create your own task signatures
5. **Explore Chain of Thought**: Compare basic prediction vs. reasoning

## Troubleshooting

### Common Issues

1. **API Key Errors**: Ensure your OpenAI API key is properly set
2. **Import Errors**: Verify all required packages are installed
3. **Model Access**: Check your OpenAI account has access to required models

### Debug Tips

- Use `dspy.inspect_history(n=1)` to see generated prompts
- Check field descriptions for clarity
- Verify input/output types match expectations

## Contributing

This is a learning repository. Feel free to:
- Add more examples
- Improve documentation
- Create additional exercises
- Share interesting modifications

## Resources

- [DSPy Documentation](https://dspy-docs.vercel.app/)
- [DSPy GitHub Repository](https://github.com/stanfordnlp/dspy)
- [OpenAI API Documentation](https://platform.openai.com/docs)

## License

This repository is for educational purposes. Please check individual component licenses for specific usage rights.

## Acknowledgments

Based on DSPy framework developed by Stanford NLP Group. Examples adapted for educational clarity and hands-on learning.