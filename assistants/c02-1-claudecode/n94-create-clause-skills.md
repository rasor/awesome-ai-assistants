Create skills

* [11.23 | The 7 Levels of Claude Skills (n94)](https://www.skool.com/robonuggets-free/classroom/750914f0?md=c9fe927bab2e4fcdb54ec630c04a299e)
  * [Claude Skills Guide](Claude%20Skills%20Guide.pdf)
  * [Anthropic's Engineers Stopped Building AI Agents (Here's What They Build Instead)](https://www.youtube.com/watch?v=IMSYKloMFrE)

Install skill `skill-creator` to create skills for you.  
Preinstalled in claude app.  
```bash
# claude
/plugin install skill-creator@claude-plugins-official
```
prompt
```prompt
From now on, use the Skill Creator every time I ask you to create a new skill, so every skill you make follows Anthropic's best practices.
```

### Level 1: Instruct

[![](./img/make-me-a-skill-with-examples.png)](https://youtu.be/IMSYKloMFrE?t=386)
```prompt
Make me a skill that turns my call notes or transcripts into a one-page proposal.
I've attached the best proposals I've ever sent, so copy and learn from their layout and tone.
```

### Level 2: Do once - then create a skill from it
Promt
```
We're going to do this task together once. Watch how I do it and every correction I make, because at the end I want you to turn this session into a skill with Skill Creator.
```
Then do your stuff
![](./img/create-skill-l2.png)

Promt at end
```
Turn what we just did into a skill.
```
![](./img/create-skill-l2-2.png)

### Level 3: Record skill, while doing

[![](./img/create-skill-l3.png)](https://youtu.be/IMSYKloMFrE?t=583)

Do your stuff (you can also record your audio) and press `Done`.  
Claude will analyse and create a skill, when you press `Save`.  

![](./img/create-skill-l3-2.png)

### Level 4: Snippet Skills

Snippet skills are shorter skills that does something that is ususally part of something more.  

#### Database skills

This database skill do some lookup...  
![](./img/create-skill-l4.png)

![](./img/create-skill-l4-2.png)

Using the data for personalized feedback  
![](./img/create-skill-l4-3.png)

#### Artifact skills

How to create artifacts like the skill-guide automaticly
![](./img/create-skill-l4-4.png)

#### Definition skills

Example 1: What I mean, when I ask for wildcard ideas  
![](./img/create-skill-l4-5.png)

Example 2: One-line: grill-me   
![](./img/create-skill-l4-6.png)

### Level 5: Import Skills

#### Anthropic's skills

![](./img/create-skill-l4-7.png)

#### [skills.sh](https://www.skills.sh/)

Prompt
```
Browse the skills on skills.sh and recommend which ones apply to my setup.
```
![](./img/create-skill-l5.png)

Promt
```
Read every file in this skill and tell me in plain English what it does, and flag anything that sends my data anywhere, before I say yes.
```
![](./img/create-skill-l5-2.png)

Ok to install? Promt
```
Tweak this skill for my own setup and personalise it, so it fits the tools, files and way of working I already have.
```

### Level 6: No Skills

The new models might benefit from not being constraint from skills, Every 6 month try without.  
Promt
```
Do this without using any of my skills, then show me how it compares with my usual
version.
```

## References
* [skills.sh/official](https://www.skills.sh/official)
* [](https://getrendo.app/?v=n94)
