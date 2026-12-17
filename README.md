# AI-Chatbot

print("Welcome to AI Chatbot!")
print("Chatbot: Hello! How can I help you?")

while True:
    user = input("You: ").lower()

    if user == "hello":
        print("Chatbot: Hello! Nice to meet you.")

    elif user == "how are you":
        print("Chatbot: I am fine. How are you?")

    elif user == "what is your name":
        print("Chatbot: I am an AI Chatbot.")

    elif user == "help":
        print("Chatbot: Sure! How can I help you?")

    elif user == "bye":
        print("Chatbot: Goodbye! Have a nice day.")
        break

    else:
        print("Chatbot: Sorry, I don't understand.")

