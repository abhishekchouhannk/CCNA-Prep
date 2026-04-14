- Artificial Intelligence (AI) use computers to simulate intelligence, allowing them to exhibit behaviors typically associated with humans, such as recognizing patterns, learning, making decisions, and solving problems. 
- Some examples:
	- Virtual Assistants: Siri, Alexa, Google Assistant
	- Recommendation Systems: Netflix, YouTube, Amazon product recommendations 
	- Self-Driving cars and robotics: Tesla FSD, Waymo
	- Chatbots: ChatGPT, virtual concierges
	- Game Play and Analysis: Stockfish (Chess), AlphaGo (Go)
	- ---- and many more

#### Machine Learning
- ML is a subset of AI that focuses on enabling computers to learn from data and improve without the need for explicit programming.
- Instead of hard-coded instructions (programmed by a human), ML algorithms identify patterns in data and make predictions based on those patterns.

##### Types of ML
- Supervised Learning: The model is trained on labeled data, where the correct answers are provided, to make predictions or classifications on new data.
- Unsupervised learning: The model is given unlabeled data and tasked with finding patterns, relationships, or groupings within the data.
- Reinforcement Learning: The model learns by interacting with an environment, receiving rewards or penalties based on its actions to maximize its performance over time.
- Deep Learning: A specialized subset of ML that uses multi-layered neural networks to handle large datasets and perform complex tasks like image recognition and natural language processing.

### Supervised Learning:
- This trains the model on a labeled dataset.
- Each input provided to the model for training has a corresponding label.
- By examining these labeled examples, the model learns the relationship between the data and the given label.
- By training on labeled examples, the model learns to classify new, unseen data with high accuracy.
- ADVANTAGES: 
	- High accurate when labeled data is available.
	- Straight forward to understand and implement
- DISADVANTAGES:
	- Requires large, labeled datasets, which can be expensive and time-consuming to create.
	- Output is limited to the labels in the training data.

#### Unsupervised Learning:
- Trains the model on an unlabeled dataset.
- No predefined labels are provided.
- The model can discover patterns, structures, or relationships within the data (without human supervision).
	- It groups (clusters) similar data points based on shared features.

![[Pasted image 20260410115953.png]]

- ADVANTAGES:
	- No need for labeled data.
	- Reveals hidden patterns that a human might fail to recognize.
- DISADVANTAGES:
	- Interpretation and labeling of the results is required.
	- Less accurate.

#### Reinforcement Learning:
- Trains a model by rewarding or penalizing its performance in a given environment to maximize its performance over time.
	- The model learns to take actions that achieve the highest reward or best outcome.
- Workings:
	- The model (or the agent) interacts with the environment.
	- It takes an action and receives feedback (reward or penalty).
	- Over time, it learns which actions lead to the best results.
- Applications include...
	- Self-Driving cars: Learning how to navigate safely by trial and error.
	- Game AI: Mastering strategies in games like Chess, Go or Video games.
	- Robotics: Teaching robots how to walk, pick up objects, or perform tasks.
- Advantages:
	- Capable of learning complex behaviors.
	- Adapts to dynamic environments.
- Disadvantages:
	- Resource intensive.
	- Risk of suboptimal learning if the reward system isn't properly designed.

#### Deep Learning:
- Uses artificial neural networks to process and learn from large and complex datasets.
- An artificial neural network is a computational model inspired by how biological neural networks like the human brain process information.
- Data is passed through multiple layers of nodes (neurons), with each layer extracting increasingly abstract features.
- The neural network can be trained using supervised, unsupervised, and/or reinforcement methods.
- ADVANTAGES:
	- Deep learning excels at handling large, unstructured datasets like images, audio and text.
	- Achieves state-of-the-art performance in tasks like image recognition, natural language processing (NLP), and autonomous driving.
- DISADVANTAGES:
	- Resource intensive.
	- The model can be a "black box", making it difficult to interpret how it arrives at its decisions.


#### Predictive and Generative AI
###### - Predictive AI
- Uses machine learning to analyze historical data and predict future outcomes or trends.
	- Security anomaly detection, weather forecasting.
###### - Generative AI
- Uses machine to learn patterns from existing data and create new content, such as text, images, or audio.
	- ChatGPT, Gemini, Midjourney, DALL-E, etc.

#### Predictive AI
- Analyzes historical data to forecast future outcomes, trends, or events.
	- The model identifies patterns and correlations in past data.
	- The learned patterns are applied to make predictions.
- Applications:
	- Healthcare: Predicting patient outcomes or disease progression.
	- Network Security: Detecting anomalies that might indicate a potential threat or failure.
	- Traffic Management: Predicting congestion based on historical and real-time traffic data.
	- Business Forecasting: Predicting sales trends or customer behavior.
	- Weather Forecasting: Analyzing meteorological data to predict weather conditions.
- ADVANTAGES:
	- Improves decision-making by providing actionable insights.
	- Detects potential problems before they occur (e.g., network issues or severe weather)
- DISADVANTAGES:
	- Requires high-quality, relevant historical data.
	- Accuracy depends on how well the patterns in past data generalize to new scenarios.

#### Generative AI
- Learns patterns from existing data and creates new content such as text, images, and audio.
	- It focuses on producing outputs that resemble the input that it was trained on.
- Applications: 
	- Text Generation: ChatGPT, Gemini, Copilot
	- Image Generation: Midjourney, DALL-E
	- Video Generation: Sora (OpenAI), Veo 2 (Google)
- ADVANTAGES: 
	- Great for creative tasks where human input is limited or time-consuming
	- Enables automation of content creation across various fields.
- DISADVANTAGES:
	- Risk of misuse (e.g., deepfakes, plagiarism).
	- Generated content is only as good as the quality of the training material.
	- Hallucinations (making up answers that are totally incorrect)

#### Predictive and Generative AI in networks
- Predictive AI:
	- Traffic Forecasting: Predict network traffic patterns to optimize bandwidth allocation and prevent congestion.
	- Security Threat Detection: Identify anomalies or suspicious patterns in real-time to mitigate potential security threats.
	- Predictive maintenance: Anticipate hardware failures by analyzing historical and current performance data, reducing downtime.
- Generative AI:
	- Network Documentation: Generate documentation for the network (network configurations, policies, etc.)
	- Configuration Generation: Automatically generate configurations for network devices based on desired policies and requirements.
	- Network Design: Suggest optimized network layouts or modifications tailored to specific business needs and workloads.
	- Troubleshooting: Produce solutions or diagnostics based on log files or error messages to resolve issues efficiently.
	- Script Generation: Automatically generate network automation scripts (e.g., Python scripts to configure network devices).

##### AI In Cisco Catalyst (a Switch) Center
- Features include
	- AI network analytics
		- Uses AI to establish baseline behavior (normal behavior) of the network.
		- Provide insights and recommendations for optimizing network performance.
		- Continuously monitor the network to predict and detect network anomalies.
	- Machine Reasoning Engine (MRE)
		- Uses AI to perform root-cause analysis when network issues arise.
		- Suggests resolutions to take automated corrective actions without requiring manual intervention.
		- Reduces downtime by identifying and resolving issues faster than traditional methods.
	- AI Endpoint Analytics
		- Identifies and classifies devices on the network, providing detailed visibility.
		- Detects unauthorized devices or unusual behavior.
		- Simplifies device onboarding by automating profiling and segmentation.
	- AI-enhanced Radio Resource Management (RRM)
		- Optimizes wireless network performance by dynamically adjusting radio settings.
		- Uses AI to balance load, reduce interference, and improve coverage across wireless access points.
- 