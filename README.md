<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Run Ollama On Your Own Machine

**Project Link:** [View Project](http://learn.nextwork.org/projects/ai-ollama-setup)

**Author:** siddharthpk nextwork  
**Email:** siddharthpknextwork@gmail.com

---

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/ai-ollama-setup_n1p5r9t3)

---

## Introducing Today's Project!

In this project, I'm going to set up my local machine to run AI models using Ollama. This involves installing Ollama, pulling a local language model like tinyllama or qwen2.5:0.5b, and verifying that I can run AI models directly on my own hardware. This will help me understand how to leverage local AI for development without relying on cloud services, giving me more control and privacy. I'm interested in this because it allows me to explore AI capabilities directly on my machine, reducing dependencies on external APIs and cloud subscriptions.

### Key tools and concepts

The key tools I used include Ollama (for pulling models) and Modelfile (for custom system prompts). Key concepts I learnt include creating an AI persona, using a custom system prompt, and achieving tailored responses.

### Challenges and wins

In this project, it took me approximately 2 hours. The most challenging part was understanding how to effectively combine Ollama, Modelfile, and custom prompts to achieve the desired persona behavior.

---

## Installing Ollama for Local AI

In this step, I'm going to install a tool called Ollama that lets me host DeepSeek on my computer. Ollama is a tool that makes it easy to host LLMs, like DeepSeek, on your own computer. You can start chatting with LLMs over your computer's terminal! Ollama takes care of downloading, installing, and running the models, so you don't have to worry about the complex setup that comes with hosting an LLM locally. Ollama also gives you more control around the LLM you're using.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/ai-ollama-setup_h4n8k2m6)

### Verifying the installation

I verified Ollama is running by using the command curl http://localhost:11434. The response I saw was Ollama is running.

---

## Pulling My First AI Model

In this step, I'm going to find and install the qwen2.5:0.5b model using Ollama. The model I'm using is qwen2.5:0.5b, which is a smaller version of the model suitable for local use.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/ai-ollama-setup_b5c9d3f7)

### Understanding model sizes

In this step, I'm going to pull a language model using Ollama. The model I'm using is qwen2.5, which is a small open-source chat model made by Alibaba. The 0.5b means it has 500 million parameters. In AI models, parameters are like tiny decision-makers that help the model recognize patterns, analyze data, and improve reasoning.

---

## Chatting with My Local AI

I chatted with my local AI by running the ollama run qwen2.5:0.5b command in my terminal and typing my prompt, "what is the capital of France?", directly into the chat session. It responded with "The capital city of France is Paris. It serves as the administrative and cultural center of the country, with its official name being "Paris de l'Orient" or simply "Paris." The city was founded in 843 AD during the Middle Ages when the French Kingdom was established around the Eixec Valley, and it gain". This is different from cloud AI because local AI models, like qwen2.5 running on Ollama, operate entirely on my own computer. This means I can use them offline, my data remains private as no external servers are involved, and I get faster responses without internet latency. 

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/ai-ollama-setup_n1p5r9t3)

---

## Exploring Local AI Limitations

In this step, I'm going to discover what Local AI models can't do and learn about RAG.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/ai-ollama-setup_d8r4t6w1)

### Understanding RAG

The AI couldn't answer your personal question because it has no prior knowledge about you. Without specific context, it can only provide generic information or make something up.

RAG stands for Retrieval-Augmented Generation. It's a technique that allows AI models to answer questions accurately by first retrieving relevant information and then using that information to generate a response.

---

## Creating a Custom AI Persona

In this project extension, I created a persona called coding-tutor. It behaves differently because I pulled a second AI model (gemma3:1b) and created a Modelfile with a custom system prompt to build a custom AI persona, which allows for tailored responses.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/ai-ollama-setup_j3k7m2n8)

---

## Wrapping Up

I did this project today to learn how to set up and run local AI models using Ollama. Another skill I want to learn is fine-tuning open-source AI models for specific tasks.

---

---
