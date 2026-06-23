def chatbot():
    print("🤖 ChatBot: Hello! I am Lumi Bot.")
    print("Type 'bye' to exit.\n")

    while True:
        user = input("You: ").lower()

        if "hello" in user or "hi" in user:
            print("🤖 ChatBot: Hi there! How can I help you?")

        elif "how are you" in user:
            print("🤖 ChatBot: I am doing great. Thanks for asking!")

        elif "your name" in user:
            print("🤖 ChatBot: My name is Lumi Bot.")

        elif "college" in user:
            print("🤖 ChatBot: I can help with college projects and assignments.")

        elif "python" in user:
            print("🤖 ChatBot: Python is a powerful programming language used in AI and Data Science.")

        elif "ai" in user:
            print("🤖 ChatBot: Artificial Intelligence enables machines to learn and make decisions.")

        elif "bye" in user:
            print("🤖 ChatBot: Goodbye! Have a great day.")
            break

        else:
            print("🤖 ChatBot: Sorry, I don't understand that.")

chatbot()