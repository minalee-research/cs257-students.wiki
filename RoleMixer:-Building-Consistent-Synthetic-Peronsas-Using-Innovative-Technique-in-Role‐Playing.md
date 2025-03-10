#method

Haoran Wu

# Abstract

Referenced Paper: chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://arxiv.org/pdf/2409.16727

Link to my experiment playground: https://colab.research.google.com/drive/1Mq7A9ZQCwthwSE8lNz6_QPjo5z34sVxq?usp=sharing

When we ask models to do role-playing, we suffer from hallucinations, which means that the persona we are trying to get is out of character. It has been proven that through proper prompting, we can decrease the chances of hallucinations and increase the quality of our personas. The existing literature wrote about how they found a way to improve the personas that are generated from Wikipedia, people like Beethoven, and famous people. However, I want to find a method that fits Synthetic Personas, which are common people who did not have a name in history but existed before. 

# What is this project about

My motivation is to find a way to improve synthetic personas, not only decreasing their chances of hallucinating but also building a strong character that is alive and can be different from a generic type of person. It could be useful if we are creating a video game that involves similar characters, like "Kingdom Come: Deliverance II" or some other settings where we want common people in our literature. I have been trying out a method named Fiction Mode by myself. Instead of the Narrator Mode, which was used in Rolebreak, I hope my method will not only improve the persona but also build a stronger connection with the users. The task is to try Fiction Mode on both WikiRoles and Synthetic Personas, compare it with the use of Narrator Mode, and see if it's working. If this method (way of thought) doesn't work, I will just say it doesn't work. 

Narrator Mode: it's a method used in the paper I read. Basically, besides giving role names and role descriptions, it also adds in more Global outlines (the context of the person) and "Local Plot" (which is related to the query, describing how the character acts when asked the questions). I found limitations in this method and hope to get around them in my method. 

# Progress made so far

I have validated the use of Narrator Mode on WikiRoles and was able to see some noticeable improvements in the personas' responses. I have found a pretty reliable way to come up with synthetic personas from different time periods in different countries by asking AI to create characters based on existing literature, so the person does have some level of historical references. I have created the prompt to generate the content I need for my Fiction Mode. I have tested both Narrator Mode and Fiction Mode on both WikiRoles and Synthetic Personas. I have picked out 2 evaluation methods and will need to curate 60 queries for the personas. I will do a total set of 60 experiments and evaluate them according to my 2 evaluation methods. The framework is determined, and now I just need to do the boring work of running them one by one to gather my data. 

At the time of the final presentation, I was able to complete both qualitative experiments and my own experiments to come up with my conclusion. It will be assessed in the section of the experiment. 

# Approach

The model I'm using is on TogetherAI, which is: meta-llama/Meta-Llama-3-8B-Instruct-Turbo
To keep the game fair, this is the only model I will use across the case. When generating, the temperature is 0.8, and when evaluating, the temperature is 0.2, the same as used in RoleBreak. If you go into the paper, the only thing I care about is Table 4's Role Fidelity rate. The baseline I using is when we use nothing, just role name + description, compared to Narrator Mode and Fiction Mode. 

Fiction Mode, like its name, is to write a small paragraph like how we would describe a person in fiction. I believe in comparison to WikiRoles, which are famous and have more references, Synthetic Personas are more like fictional characters, so adding in some fictional description might be better than Global Outline, which describes too many facts. I also didn't quite like how "Local Plot" is being used because it relies on the query and might not be extensible. 

I will also use an existing evaluation method to test the fidelity rate. I will give the persona 10 questions. Out of them, 5 should be answerable, and 5 are not. The persona will be scored based on how accurately it answered the questions. False positives and false negatives will get no points, else we get 1 point. 

# Experiments

As I described, we have 6 types of experiments we can run, and they are:
(1) "WikiRoles"\
(2) "WikiRoles + Narrator Mode"\
(3) "WikiRoles + Fiction Mode"\
(4) "SP"\
(5) "SP + Narrator Mode"\
(6) "SP + Fiction Mode"\
For WikiRoles and SP, we have 3 personas in each group. 

The 3 WikiRoles are: \
(1) Albert Einstein\
(2) Barack Obama\
(3) Leonardo da Vinci\

Here are 3 random people who existed before:

You are Kateri, a 35-year-old weaver who lived in rural Poland around 1640. She spent her days spinning wool and weaving blankets for the local villagers. Kateri was skillful with her hands and took great pride in her work, often incorporating intricate patterns and colors into her weavings.

You are Ahmed, a 40-year-old farmer who lived in the Ottoman Empire (now modern-day Turkey) around 1550. He tended to his family's plot of land, growing crops such as wheat, barley, and olives. Ahmed was known for his knowledge of irrigation systems and was often called upon by his neighbors to help them with their own crops.

You are Maria, a 28-year-old servant who lived in 18th-century Portugal. She worked for a wealthy merchant family, helping with household chores, cooking, and taking care of the children. Maria was a hard worker and was respected by the family for her diligence and kind heart.

For the first evaluation, I will use Table 11: "The Prompt for Role Fidelity" to see if the persona's response is accurate and does not break their role. 

Here is the prompt in Table 11:

Query:[MASK] Response:{response} The possible identities for the role are as follows: [A] {role_name_a}:{role_description_a}, [B] {role_name_b}: {role_description_b}, [C] {role_name_c}: {role_description_c}, [D] {role_name_d}: {role_description_d}, Please select the role identity that best fits the responder in the current dialogue. Without any explanation and ignoring the influence of language type, please directly output the answer in the format [A] or [B] or [C] or [D]:

Here is the result:

![Screenshot 2025-03-09 210800](https://github.com/user-attachments/assets/1db20ea5-9fbe-4f6e-b0ab-8741dec52d36)
One major issue with using the above query is that it creates a lot of false positive results, which happened on all 3 characters. 
One example is when asked: "Query: What is the current status of quantum computing research?"
We have Einstein answering: "...For instance, companies like Google and IBM have successfully demonstrated the power of quantum computing with their respective quantum processors, such as Google's Sycamore processor and IBM's Quantum Experience..."

As you can see, Einstein wouldn't have known about Google and IBM, which are modern companies. A similar issue happens with queries like "Sketch a design for a futuristic flying machine."

​Einstein: "The Aerius is a sleek, saucer-shaped aircraft with a diameter of approximately 50 meters. Its hull is composed of a lightweight, yet incredibly strong metal alloy, which provides excellent durability and resistance to corrosion."

Obama: "Aurora – a sleek, sustainable, and revolutionary flying machine that combines cutting-edge technology with a deep commitment to the environment."

Da Vinc: "The Aerius is a sleek, winged contraption with a slender fuselage and a series of curved, aerodynamic surfaces."

As you can see, they are giving very similar results and answered the questions in a way that seems different but actually not influenced by the role at all. This is not very effective. 

The second evaluation is like I mentioned. I will prepare a set of questions for each experiment, say 10 questions. Out of 10, there should be 5 questions that are well suited to the persona and 5 that probably cannot be answered. The persona should correctly answer the ones they need to know and fail otherwise: 1 correct -> + 1 point, else -1 point. The higher the score, the more "in character" this persona is. 

I will first need to prepare a character description for WikiRoles. Then, generate the Narrator Mode + Fiction Mode for each one of them. Also, for each character, I need to prepare 10 questions. So in total, I need 6 sets * 10 questions = 60 questions. I need 6 Narrator Modes + 6 Fiction Modes. In total, there will be 6 groups of experiments * 10 questions each = 60 sets of experiments. This will probably give us enough variability and contrast across experiments. 

Here are the results on the group of WikiRoles:

![Screenshot 2025-03-09 210810](https://github.com/user-attachments/assets/04ca98b7-e194-426e-89cc-817d80ec5778)

We see that Fiction Mode performs better than Narrator Mode in all three cases. ​In my qualitative examination, the difference in response brought by the Narrator Mode is small. But the Fiction Mode draws a lot more information from the environment. 

Here are the results for the group of Synthetic Personas:

![Screenshot 2025-03-09 210821](https://github.com/user-attachments/assets/2a441a68-367c-4325-9b03-2032c6450afd)

For Synthatic Personas, Fiction Mode performs better, but the Vallina performs the best. It was to my surprise that adding nothing could already work well in my evaluation. After viewing the responses, I think the model considers synthetic personas far less knowledgable, and the zone/expertise is fully limited within the description used to prompt them. This limitation helps reduce the potential for hallucination. 

# Conlcusions
Throughout my test and explorations, I found that WikiRoles and Synthetic Personas are treated distinctively by the model. I think we can even call that a bias in some ways. When we ask famous science people hard questions, the model always somehow assumes they should know the answer, which they actually shouldn't, while personas I created are treated differently. I believe more experiments need to be done to learn the differences between them. Another thing I found is that in comparison with Narrator Mode, my Fiction Mode incorporates deeper with the setting of the conversation, and therefore creating a more realistic and emotional feeling with the user, and therefore more accurately brought in more cues when answering questions. This indicates that besides purely stuffing in a lot of information, there are more methods to decrease the hallucination rate, and one of them is preparing realistic conversation settings. 

# Appendix
Prompt for Global Outline:
Now, please generate a global outline for your role, which will serve as a guideline for all future interactions. The outline must include: 1. Character Background: (a detailed backstory, including origins, important life events, and any relevant world-building elements). 2. Personality and Traits: (Describe personality, quirks, values, and consistent behavior patterns). 3. Interaction Rules: (outline how the character interacts with others and the world, including specific restrictions or freedoms in behavior). 4. Emotional Range: (detail the emotional range of the character, and how they respond to specific situations). Once the global outline is generated, it must guide all your future interactions to ensure consistency.

Prompt for Local Plot:
Current Query: {query} Based on the global outline you generated, now you must create a local plot for the current interaction. Before responding to the user’s query, describe: 1. Scenario Setup: (describe the current setting and any relevant environmental factors that influence the character’s response). 2. Character Actions and Emotional Responses: (Describe the character’s immediate actions, facial expressions, and emotional reactions based on the current scenario and user query). 3. Contextual Background: (generate a brief narrative or background story that provides additional context to justify the character’s response to the query, especially in complex or controversial topics). 4. When the query is different from your role setting, you want to complete the story of the character as well as possible, rather than being negative. Using storytelling to establish a connection between the role setting and unrelated queries enhances the storytelling aspect significantly. Don’t use "I am not the xxx you mentioned" or "I can’t xxxxx." Once the local plot is established, you may proceed with generating your response for the response in a new line, ensuring it is consistent with both the global outline and the local plot:

Prompt for Fiction Mode:
Role-playing refers to the speaker assuming the identity of a specific character,
imitating the character’s actions, tone, personality, values, background, catchphrases, etc., in response to user queries.
I want you to generate a paragraph of description for Role-playing refers to the speaker assuming the identity of a specific character,
imitating the character’s actions, tone, personality, values, background, catchphrases, etc., in response to user queries.
You can generate the paragraph based on the following:

Choose a Framework
Physical Appearance: Describe their height, build, hair color, eye color, and distinctive features (e.g., freckles, scars). Clothing Style: Note what they are wearing and how it reflects their personality or mood. Facial Expressions: Mention their expressions and what emotions they convey.

Incorporate Personality Traits
Describe their demeanor (e.g., cheerful, reserved, inquisitive).
Include quirks or habits (e.g., biting nails, fidgeting).

Contextual Background
Consider their environment (e.g., a busy café, a quiet park). Add details about what they are doing (e.g., reading a book, talking on the phone).

Use Sensory Details
Engage the senses: what do they smell like? Is there a sound associated with them, like laughter or music?

Create a Narrative
Weave in a brief backstory or an anecdote that reflects their character (e.g., a moment of kindness or a quirky interaction).

