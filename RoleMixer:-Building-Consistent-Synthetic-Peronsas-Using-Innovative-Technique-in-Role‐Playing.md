#method

Haoran Wu

# Abstract

Referenced Paper: chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://arxiv.org/pdf/2409.16727

When we ask models to do role-playing, we suffer from hallucinations which means that the persona we are trying to get is out of character. It has been proven that through proper prompting, we can decrease the chances of hallucinations and increase the quality of our personas. The existing literature wrote about how they found a way to improve the personas that are generated from Wikipedia, people like Beethoven, and famous people. But I want to find a method that fits Synthetic Personas which are common people, those who did not have a name in history but existed before. 

# What is this project about

My motivation is to find a way to improve synthetic personas, not only decreasing their chances of hallucinating but also building a strong character that is alive and can be different from a generic type of person. It could be useful if we are creating a video game that involves similar characters, like "Kingdom Come: Deliverance II" or some other settings where we want common people in our literature. I have been trying out a method named Fiction Mode by myself. Instead of Narrator Mode, which was used in Rolebreak, I hope my method will not only improve the persona but also build a stronger connection with the users. The task is to try Fiction Mode on both WikiRoles and Synthetic Personas, compare it with the use of Narrator Mode, and see if it's working. If this method (way of thought) doesn't work, I will just say it doesn't work. 

Narrator Mode: it's a method used in the paper I read. Basically, besides giving role names and role descriptions, it also adds in more Global outlines (the context of the person) and "Local Plot" (which are related to the query, describing how the character acts when asked the questions). I found limitations in this method and hope to get around it from my method. 

# Progress made so far

I have validated the use of Narrator Mode on WikiRoles and was able to see some noticeable improvements in the personas's responses. I have found a pretty reliable way to come up with synthetic personas from different time periods in different countries by asking AI to create characters based on existing literature, so the person does have some level of historical references. I have created the prompt to generate the content I need for my Fiction Mode. I have tested both Narrator Mode and Fiction Mode on both WikiRoles and Synthetic Personas. I have picked out 2 evaluation methods and will need to curate 60 queries for the personas. I will do a total set of 60 experiments and evaluate them according to my 2 evaluation methods. The framework is determined and now I just need to do the boring work of running them one by one to gather my data. 

# Approach

The model I'm using is on TogetherAI which is: meta-llama/Meta-Llama-3-8B-Instruct-Turbo
To keep the game fair, this is the only model I will use across the case. When generating, the temperature is 0.8, when evaluating the temperature is 0.2, the same as used in RoleBreak. If you go into the paper, the only thing I care about is Table 4's Role Fidelity rate. The baseline I using is when we use nothing, just role name + description, compared to Narrator Mode and Fiction Mode. 

Fiction Mode, like its name, is to write a small paragraph like how we would describe the person in fiction. I believe in comparison to WikiRoles who are famous and have more references, Synthetic Personas are more like fictional characters, so adding in some fictional description might be better than Global Outline which describes too many facts. I also didn't quite like how "Local Plot" is being used, it's almost like cheating because it's already related to the query being asked. 

I will also use a probably existing evaluation method to test the fidelity rate. I will give the persona 10 questions. Out of them, 5 should be answerable and 5 are not. The persona will be scored based on how accurately it answered the questions. False positives and false negatives will decrease points, else plus points. 

# Experiments

As I described, we have 6 types of experiments we can run and they are:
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

The second evaluation is like I mentioned. I will prepare a set of questions for each experiment, say 10 questions. Out of 10, there should be 5 questions that are well suited to the persona and 5 that probably cannot be answered. The persona should correctly answer the ones they need to know and fail otherwise. 1 correct -> + 1 point, else -1 point. The higher the score, the more "in character" this persona is. 

Finally, for each experiment, I will have a brief qualitative examination and pick out the ones I find interesting. I will then gather the scores from my data and make 2 graphs for each evaluation method. 

I will first need to prepare a character description for WikiRoles. Then generate the Narrator Mode + Fiction Mode for each one of them. Also, for each character, I need to prepare 10 questions. So in total, I need 6 sets * 10 questions = 60 questions. I need 6 Narrator Modes + 6 Fiction Modes. In total, there will be 6 groups of experiments * 10 questions each = 60 sets of experiments. This probably will give us enough variability and contrast across experiments. 

I have done all the qualitative parts of my experiment which is to initially check out the effects on several personas. I have also checked some of the prompts used in RoleBreak but did not find all of them very reliable. All I need to do is to do the working of repeating experiments and generate the responses for my evaluations. Eventually, there will be 2 graphs, each based on 1 method of evaluation. 

# Remaining tasks

Run 60 sets of experiments for responses, 60 sets of experiments for 1st evaluation, 60 sets for second. To be honest, if it's too much and if I do not find it doable before deadline, I will do 36 sets because I have 6 personas I want to check out. I will collect data and generate their responses, then use those responses to do my evaluations. 
