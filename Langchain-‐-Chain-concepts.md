LangChain supports various types of chains to handle different workflows and use cases. Here are the main types of chains along with examples to illustrate their usage:

1. Simple Sequential Chain
Concept: The output of one step is used as the input for the next step.

Example:

from langchain import PromptTemplate, LLM, Chain

# Define the first prompt template
prompt_template1 = PromptTemplate("What is the capital of France?")
llm1 = LLM(model_name="gpt-3.5-turbo")

# Create the first chain
chain1 = Chain(prompt_template1 | llm1)
response1 = chain1.invoke()

# Use the output of the first chain as input for the second chain
prompt_template2 = PromptTemplate(f"What is the population of {response1}?")
llm2 = LLM(model_name="gpt-3.5-turbo")

# Create the second chain
chain2 = Chain(prompt_template2 | llm2)
response2 = chain2.invoke()

print(response2)
Explanation: The first chain asks for the capital of France. The response ("Paris") is then used in the second chain to ask for the population of Paris.

2. Regular Sequential Chain
Concept: Can handle multiple inputs and outputs, allowing for more complex workflows.

Example:

from langchain import PromptTemplate, LLM, Chain

# Define the first prompt template
prompt_template1 = PromptTemplate("What is the capital of France?")
llm1 = LLM(model_name="gpt-3.5-turbo")

# Create the first chain
chain1 = Chain(prompt_template1 | llm1)
response1 = chain1.invoke()

# Define an external input
external_input = "2024"

# Use the output of the first chain and the external input for the second chain
prompt_template2 = PromptTemplate(f"What is the population of {response1} in {external_input}?")
llm2 = LLM(model_name="gpt-3.5-turbo")

# Create the second chain
chain2 = Chain((response1, external_input) | llm2)
response2 = chain2.invoke()

print(response2)
Explanation: The first chain gets the capital of France. The second chain uses this output along with an external input ("2024") to ask for the population of Paris in 2024.

3. Parallel Chain
Concept: Executes multiple chains in parallel and combines their outputs.

Example:

from langchain import PromptTemplate, LLM, ParallelChain

# Define prompt templates
prompt_template1 = PromptTemplate("What is the capital of France?")
prompt_template2 = PromptTemplate("What is the capital of Germany?")
llm = LLM(model_name="gpt-3.5-turbo")

# Create parallel chains
chain1 = Chain(prompt_template1 | llm)
chain2 = Chain(prompt_template2 | llm)
parallel_chain = ParallelChain([chain1, chain2])

# Invoke the parallel chain
responses = parallel_chain.invoke()

print(responses)
Explanation: This example runs two chains in parallel to get the capitals of France and Germany simultaneously.

4. Conditional Chain
Concept: Executes different chains based on certain conditions.

Example:

from langchain import PromptTemplate, LLM, ConditionalChain

# Define prompt templates
prompt_template1 = PromptTemplate("What is the capital of France?")
prompt_template2 = PromptTemplate("What is the capital of Germany?")
llm = LLM(model_name="gpt-3.5-turbo")

# Define condition function
def is_france(input):
    return input.lower() == "france"

# Create conditional chain
chain1 = Chain(prompt_template1 | llm)
chain2 = Chain(prompt_template2 | llm)
conditional_chain = ConditionalChain([(is_france, chain1)], default_chain=chain2)

# Invoke the conditional chain
response = conditional_chain.invoke("France")

print(response)
Explanation: This example uses a condition to decide which chain to execute based on the input. If the input is "France," it runs the first chain; otherwise, it runs the second chain.

5. Loop Chain
Concept: Repeats a chain a specified number of times or until a condition is met.

Example:

from langchain import PromptTemplate, LLM, LoopChain

# Define a prompt template
prompt_template = PromptTemplate("Tell me an interesting fact.")
llm = LLM(model_name="gpt-3.5-turbo")

# Create a loop chain
chain = Chain(prompt_template | llm)
loop_chain = LoopChain(chain, num_loops=3)

# Invoke the loop chain
responses = loop_chain.invoke()

print(responses)
Explanation: This example runs the same chain three times, collecting an interesting fact each time.