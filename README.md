## Design and Implementation of LangChain Expression Language (LCEL) Expressions

### AIM:
To design and implement a LangChain Expression Language (LCEL) expression that utilizes at least two prompt parameters and three key components (prompt, model, and output parser), and to evaluate its functionality by analyzing relevant examples of its application in real-world scenarios.

### PROBLEM STATEMENT:


To develop a simple text generation application using LangChain Expression Language (LCEL) by integrating a prompt template, a language model, and an output parser. The application should accept user inputs such as topic and language as prompt parameters, generate relevant content using the language model, and display the output in a clear and structured format. The functionality of the application is tested using different inputs to verify the accuracy and consistency of the generated responses.


### DESIGN STEPS:

#### STEP 1:
Import necessary libraries (langchain, openai, dotenv).


#### STEP 2:

Define a prompt template with two parameters (concept, audience).


#### STEP 3:
Initialize the LLM model (ChatOpenAI) and Use an output parser (StrOutputParser) for clean responses then Combine prompt, model, and parser into an LCEL chain and invoke with inputs.


### PROGRAM:
```

# Step 1: Import required libraries
import os
from getpass import getpass

from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_openai import ChatOpenAI

# Step 2: Get OpenAI API key
if not os.getenv("OPENAI_API_KEY"):
    os.environ["OPENAI_API_KEY"] = getpass("Enter your OpenAI API key: ")

# Step 3: Create the prompt template
prompt = ChatPromptTemplate.from_template(
    "Explain {topic} in simple English for {audience}. "
    "Give a short explanation and one practical example."
)

# Step 4: Initialize the OpenAI model
model = ChatOpenAI(
    model="gpt-4.1-mini",
    temperature=0
)

# Step 5: Create the output parser
output_parser = StrOutputParser()

# Step 6: Create the LCEL chain
chain = prompt | model | output_parser

# Step 7: Execute the chain
result = chain.invoke({
    "topic": "BTS",
    "audience": "ARMY"
})

# Step 8: Display the result
print("LCEL OUTPUT:")
print(result)
```



### OUTPUT:


<img width="1117" height="288" alt="Screenshot 2026-12-01 094150" src="https://github.com/user-attachments/assets/b4503a73-5eca-4827-ace5-531be17aa00d" />



### RESULT:

Hence the programme is successfully executed.

