# Introducing ConverDocs: Your Conversational Documentation Companion

Welcome to **ConverDocs**, a groundbreaking system that transforms traditional software documentation into a user-friendly conversational format. With ConverDocs, interacting with your software documentation feels as natural as chatting with a knowledgeable friend or, dare we say, ChatGPT. This innovative approach is designed to empower users by providing on-demand assistance tailored to their needs, ensuring a smooth and frustration-free experience.

## Simplified Learning

Traditional software documentation often involves extensive reading, layered complexities, and jargon that may not align with your current familiarity with the software or understanding of the concepts. ConverDocs changes the game by allowing you to learn how to use the software by simply asking, "How do I do this?" Through a dynamic exchange of questions and answers, our chatbot guides you through tasks and helps you overcome unique obstacles that may arise during your journey.

## Personalized Assistance

ConverDocs doesn't stop at giving you a general overview. It adapts to your needs, even allowing you to request simpler explanations with phrases like, "I don't understand, please explain in simpler terms." This personalized troubleshooting ensures that you're always on the right track, reducing frustration and opening doors to advanced features that may have seemed out of reach due to complexity or excessive reading requirements.

## Powered by Advanced Technology

Behind the scenes, ConverDocs employs state-of-the-art technology, including Retrieval Augmented Generation (RAG) to extract precise knowledge from the documentation based on your search queries. This knowledge is then seamlessly integrated into conversations using the Azure OpenAI Service, powered by the GPT 3.5 Turbo model. Expect accurate answers with direct references to the documentation, enhancing your understanding and confidence.


```mermaid

graph TD;
    subgraph User
        A((User))
        A-->B(Ask: "How do I do this?")
        B-->C(Chatbot)
    end

    subgraph Documentation
        D[Retrieve Knowledge]
        C-->D
        D-->E[Azure OpenAI Service]
        E-->F(GPT 3.5 Turbo Model)
    end

    subgraph System
        G{ConverDocs}
        G-->H(Troubleshooting)
        G-->I(Advanced Features)
    end

    subgraph Interaction
        J(User Request)
        H-->J
        I-->J
    end

```