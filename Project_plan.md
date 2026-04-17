Project Title:

-Customer Service

Target User, Workflow, and Business Value:

-The target user would be the company, most preferably the part of a company that handles conversing and problem-solving regarding customer complaints and feedback.

-The recurring task I am improving is how customer complaints and support are handled (i.e., giving customers fast and reliable solutions for simpler complaints that do not need human intervention to sort out, leaving complex problems to humans).

-The workflow begins with a customer calling the company, or contacting it by text or email, and ends with a trained AI agent perceiving the information and making the best solution that fits the customer's needs and feedback, whether positive or negative.

-Better performance for this workflow matters because it can help solve customer problems that aren't too complex to sort out, leaving feedback from customers that requires more intense review to be handled by humans separately from simpler customer problems.

Problem Statement and GENAI Fit:

-My system will receive customer complaints, read them, and give a solution to a customer's problem, asking any additional questions if needed in order to provide the best response a customer would need. If it identifies a problem it cannot feasibly handle without human input, it will automatically send the customer to a human to solve the problem.

-"What part of the workflow benefits from language models, reasoning, retrieval, generation, or agentic behavior": The agent's/system's response to a customer's complaint/feedback.

-A simpler non-AI tool would not be enough because the system would have to be an expert at its specific task and have an understanding of many possible inputs it could receive in order to produce good outputs.

Planned System Design and Baseline:

-Customer calls → Customer is asked for contact details by an automated voice assistant → Customer waits on hold until an agent becomes available → Agent picks up and asks how they can help → Customer explains their issue → Agent asks for clarifications → Agent opens a ticket if needed → Agent provides a solution OR escalates the issue to the right person

-Evaluation design: I will test several outputs from the system by rating how well they respond to a multitude of inputs based on real customer service questions and requests. Reasoning models or chain-of-thought prompting: The system will be fed examples of successful outputs and solutions to customer feedback and will learn which situations it can handle on its own and which scenarios will need human input.

-I plan to compare the system with a Non-agent

-The app I plan to build will be a customer service app related to an unnamed company for those who wish to ask questions, report problems, or provide general feedback. The customer service system/AI agent will be able to provide fast and reliable solutions to problems that are simple/manageable enough to solve directly. If a problem provided by a customer is too complex, the system will direct the user to a human to help solve the problem.

Evaluation Plan:

-Success for this workflow will be the system being able to handle problems that can be resolved easily without human input, such as refunds, general questions about company policies, and help with orders such as tracking.

-I will measure accuracy, effectiveness, and speed.

-The test set will include roughly 30 sets of unique inputs that resemble ones a customer would likely make. The size might increase or decrease depending on how much information is needed for the system to produce consistently efficient results.

-I will compare the system against the baseline by evaluating how well responses perform for the trained agent model compared to how it started with minimal training data.

Example Input and Failure Cases:

-Normal case: Customer asks about delivery time for the item they ordered from the company. (A good output should give the customer the specific time or day their delivery will arrive by looking at the company's database for active deliveries after verifying the customer's identity.)

-Normal case: Customer asks about certain policies they are confused about or need more information on. (A good output would pull up the company's regulations and guidelines relating to customers and relay them in response to the customer's question.)

-Normal case: Customer asks to place an order on the phone. (A good output would direct the customer to an ordering page or where they can place an order from the company's homepage.)

-Fail case: Customer asks to order a delivery and specifies items/goods they want in their order.

-Fail case: Customer asks about a missing order and how the delivery has been delayed twice over the past two days. (A very complicated complaint that the AI agent would not be able to answer without full human input and monitoring of the customer's account and discrepancies.)

Risk and Governance:

-The system could fail if a customer asks something that does not abide by the set directive it is supposed to answer. For example, if someone tries to make a full delivery order, the system would not be able to fulfill the request as it is only meant for a narrow purpose (answering questions related to general customer support services).

-The system should not be trusted with performing highly complex tasks that go beyond the boundaries of what it has been trained to do.

-If the system realizes that the input it is given is too large of a task to complete given its training, it should immediately reroute the customer to a human agent.

-Some cost concerns could be how much it would cost to constantly keep the AI agent active if it is hypothetically connected to a larger server.

Plan for Week 6 Check-In:

-The part of the app I expect to have running will be the AI agent itself, where it takes in customer inputs and outputs solutions accordingly.

-I expect to have the training on the 30 (or more) input examples implemented into the AI agent.

-I expect to be able to test how well the system responds to different questions when comparing my trained model to a more standard/basic model.
