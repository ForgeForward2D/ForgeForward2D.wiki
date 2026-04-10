# 27.03.2026 - Kickoff
This is our first blog entry. In today's lecture, we did a kickoff for the game. We found our group and sat together to brainstorm and define our game vision.
From our rough ideas, we came to an actual plan and division of work for the following week.

<img width="686" height="447" alt="Screenshot 2026-03-06 at 12 13 20" src="https://github.com/user-attachments/assets/436cffed-2cf8-471a-955d-c70c89c7e695" />

On Wednesday, we met again, reviewed what was done so far, and discussed the todos until next Friday for the MVP presentation:

![todos1](https://github.com/user-attachments/assets/a01256f5-4aa8-4a72-bd63-ca4d31523cbd)

# 06.03.2026 - Week 1
In the last week, we could implement all the planned features except of the tool animation and the optional tasks.

<img width="862" height="457" alt="Screenshot 2026-03-06 at 12 36 47" src="https://github.com/user-attachments/assets/5bb01d41-253c-4334-a207-91c2fa55a01e" />

We recognized the limitations of GitHub x Unity as files get very large and a PR can have easily more than 60k lines of added code. This leads us to concentrate more on splitting the code, so that merge conflicts occur as seldom as possible. With the architecture thoughts from today, we will continue concentrating on keeping things separated.

We could collect a lot of feedback that we sorted (out) and enriched with our own thoughts:

![todos2](https://github.com/user-attachments/assets/260876c6-5717-4255-b714-d6397da79b71)

For the next week, we plan on the following:

![todos1](https://github.com/user-attachments/assets/f592eea6-3cd9-4791-8ea5-94f0fb186dca)

# 11.03.2026
Short mid-week-blog-article: We already implemented some of our features and more are in production: Tools are available and the logic works, blocks have loot tables, treasures are introduced in the game, and the player has a hotbar with tools now.

But we experienced a significant issue: While merging, certain settings were lost and we could not identify what happened (we had empty commits, and our game broke. By reverting the empty commit, everything worked again.) After long confusion and research we found out that our git settings treated the `SampleScenery.unity` file as a binary leading to drops of one of the incoming changes into the merge-commit - SILENTLY, so no one recognized anything. From now on, we treat these kind of files as text again to get rid of these annoying problems. 

# 12.03.2026 - Week 2
This week, our main focus was on architecture. While we had a lot of additional features to implement, every PR was reviewed with a special view on fitting into the existing architecture (and we will do this in future, but for now, we had to force us to "train" it ;)

We drew our current architecture and agreed to follow it, and only change (or extend) if necessary:

![architecture_diagram](https://github.com/user-attachments/assets/8bbcac75-4c92-4ea3-945f-aaffb8ebcc02)

(e.g., PR 16 will extend this as it introduces replaceable items in the hand, so a playerhand controller is needed.)

In our work after our MVP-work, we recognized that preserving the structure and architecture we agreed on, is hard, and takes much more time than just producing features for an MVP. Our PR reviews for instance, took much longer and needed more iterations; Clear, frequent, and unambiguous communication became way more important.

For these reasons, nearly half of our big features are still in the pipe (in review). Tools, a hotbar, and the 3D player animations are finished. Crafting table, new 3D tool animations, and achievements are prepared, but not finished and approved, yet.

## Addictive Patterns
We discussed a lot about how to introduce addictive patterns into our game and how to make our game play-worthy:

### Target group
*Explorer*

### Things we already have (planned)
- creating an initial point of interest: you see directly what the game is about with story, and previews on the later game
- fast progression slowing down with progress made: exponential resource requirements

### Things to do in the future
- mini icon in a corner of the UI on how to interact with the targeted block (making it easier for starters -> Come and Try it)
- loot boxes, random loot tables, treasures can be found hidden in sand
- achievements

### Todos for next week:
![current_todos](https://github.com/user-attachments/assets/d4a37d98-54ad-4fc6-a089-453f33466bd4)

# Big refactor
In week 2, we had major issues with merge conflicts, mostly in our `SampleScene.unity`, a 10.000+ lines yaml file describing every object in our scene. That meant that virtually all commits modified this file in some way.
When trying to merge them, there were many problems like duplicate ids and objects missing, which introduced many bugs that were hard to catch, especially if they were from someone else's feature. The only solution we found was just taking the scene.unity as it is on main and redoing all modifications you did to arrive at a consistent state.

To tackle this problem, we decided that one of our team members would spend his time for the week to do a major refactor, where they could not only fix this, but also apply more of the architectural patterns we discussed the week prior.

One solution that came to mind was putting everything in prefabs, Unity's version of a template. Referencing a prefab instead of defining the object can reduce the size of the `Scene.unity` down from 100+ lines to only a dozen. However, a major drawback is that now, you loose the ability to easily modify the objects in your scene and if you do, introduce two versions of each object, the prefab and the actual instance. This is why, after trying it out, we did not implement it for the project.

The solution we landed on was splitting the scene into multiple subscene. While these are still large yamls, which are not ideal to merge, these splitted ones are much more manageable. We decided on 4 scenes: `Main.unity` (coordinator/game manager), `Player.unity` (Player, Camera, etc.), `World.unity` (Tilemaps) and `UI.unity` (UI canvases for inventory, crafting etc.).
The downside is, that we had a lot of direct references, set in the unity inspector, to handle communication between all components across these 4 areas. This forced us too employ a heavily event driven architecture, which also had the upside of reducing a lot of the coupling for our cleaner architecture.

## UI state machine
![ui_states](https://github.com/user-attachments/assets/e8cf5821-ccee-4c7b-84ac-465215fe64cc)

## New architecture
![architecture_diagram](https://github.com/user-attachments/assets/6cf37b1d-fda3-4688-9ae5-6ffbab0a710f)

# 20.03.2026 - Week 3
Last week, we concentrated on addictive patterns. Among our [big refactoring](#big-refactor) project as a remainder from week 2, all our tasks for this week were related to making our game more play-worthy, and keeping the player playing:
- Rare blocks are hidden in clay blocks
- Treasures all over the starter level make it easier for the player to make progress, and prevent boredom
- Small icons in the right bottom corner indicate how to interact with certain blocks, making the game more beginner friendly motivating the player to **come and try it**
- Small mushroom mobs (still without any function) run around the world bringing life into the world
- Automatic world creation allows for generating huge worlds addressing the spirit of discovery inside the **explorers**
- An extended progression system (especially in crafting recipe book) motivates the player to **come back**

Furthermore, we designed a story line which we will follow in the next weeks to round out the game. All our following development will be directed into the direction of this vision: 

<img height="300" alt="Screenshot 2026-03-20 at 07 25 24" src="https://github.com/user-attachments/assets/c6f15c9f-85b9-4f56-ba10-e85fec6c3702" />

<img width="1510" height="1307" alt="Screenshot 2026-03-20 at 07 26 02" src="https://github.com/user-attachments/assets/f068df89-e8ab-437e-ba94-34fad911afbd" />

## Game analytics
For game analytics, we plan to collect data on every:
- block break
- crafted item
- tool usage
- item collected
- items lost due to mob steals
- walking distance
- pressed keys in combination with fired event (to get data on how often unbreakable blocks are targeted etc.)

With these data, we get a comprehensive picture of the state the player was in when leaving the game. We can use these data to add additional achievements, and implement small tips for the player to advance.

## Planning for next week
![current_todos](https://github.com/user-attachments/assets/06a05af0-e581-4bf4-b243-92f94b1f9223)

# 27.03.2026 - Week 4
This week's focus lay on the implementation of analytics. We reimplemented our achievements system, and introduced a tracker. This tracker now collects all data on block breaks, crafting actions, interactions with blocks, item collects, ...

We also introduced the following features:
- mobs can chase the player
- mobs can steal resources from the player if the player stays near them
- NPCs with dialogue
- new textures for portals, anvil, new achievements, new levels

For the next two weeks, we plan to round out our game. With the analytics we collect, some adjustments in the game logic will be made. Additionally, the story line will be finished (with complete dialogues with the NPCs), and some features for that we found no time in the last weeks will be introduced (e.g. customizable lighting/view distance per level).

Our new portal, anvil and npc (mushroom) textures:

<img width="662" height="344" alt="Screenshot 2026-03-27 at 08 35 08" src="https://github.com/user-attachments/assets/c5e9b62a-a44b-46f7-83d7-f2558a147942" />

The new mine level:

<img width="851" height="480" alt="Screenshot 2026-03-27 at 08 37 44" src="https://github.com/user-attachments/assets/8fd6094e-b849-464d-b7cd-87029189ec5f" />

We decided to add some analytics to our game and save them in a csv format. We record when the player reaches each achievement and the tracking data, the number of blocks broken, items receive etc.


## Planning for the next two weeks

![current_todos](https://github.com/user-attachments/assets/4b836a1d-d751-49b7-92bc-2ae31e8f1ff0)

For the next two weeks, we will focus on polishing the game. The main changes will be properly balancing the tools and their crafting cost, adding more npcs and a story. There will also be a redesign of the central map.

Besides this, there will be a focus on utilizing the analytic by conducting play tests, gaining insights and using these insights to improve our game.

Finally, we will create the final presentation and refine our blog articles due to the course coming to an end.

# 10.04.2026 - Weeks 5 & 6
In our last 2 weeks, we slowed down the pace of implementing new features. The focus lay on fixing existing bugs and polishing our analytics.
One of these bugs we fixed was the camera bug: Sometimes, when the player was at a certain position, there was a 1 pixel wide white stripe between 2 blocks. This problem is called [Tile Map Bleeding](https://stackoverflow.com/questions/74706535/how-can-i-remove-the-unintended-line-in-unity-generated-by-tilemap) and is a common GPU problem. We fixed it by adding a 1 pixel border around every tile we use for blocks.
Our analytics are collected with a tracker while the game is played and they are written into a CSV file when quitting. We collect blocks broken, tools used to break blocks, items collected, items crafted, portal usages, opening of certain UI pages (crafting, inventory, ...), and NPC interactions, as well as every achievement (with timestamp) as the achievement system is deeply intertwined with the tracker. For tracking reasons, it is also possible to create hidden achievements that don't get displayed for the player, but included into the tracking statistics.

Among bugfixing and analytics, we also rounded out the game to have a story line and make it play-worthy: We added the final levels, added a starting- and end-NPC, and based on our findings revised and balanced the crafting recipes, fine-tuned some parameters such as the aggressiveness of mobs (how fast they steal resources) or the breaking speed of tools (e.g. for sand).

Here is a sample of the analytics we collected from our playtesters:

<img width="406" height="924" alt="Screenshot 2026-04-10 at 08 45 14" src="https://github.com/user-attachments/assets/a579b5f2-a1d3-4d99-ac9f-1d6bdb7c8228" />

<img width="400" height="316" alt="Screenshot 2026-04-10 at 08 46 23" src="https://github.com/user-attachments/assets/c5a770c0-f863-45e8-9e6b-2a942c9afbaf" />



Some impressions of the final game:

<img width="528" height="332" alt="image" src="https://github.com/user-attachments/assets/f5cdc9be-9d56-41cf-9027-a9e3e6a6c27f" />

<img width="528" height="331" alt="image" src="https://github.com/user-attachments/assets/52259f35-ee47-45ae-9457-7b5b88dc89bd" />

<img width="528" height="331" alt="image" src="https://github.com/user-attachments/assets/00ff817f-2173-4787-9cc3-16e2cb455fab" />

<img width="528" height="331" alt="image" src="https://github.com/user-attachments/assets/30512d89-4056-456e-a6e2-7f9d7253f741" />

<img width="418" height="262" alt="image" src="https://github.com/user-attachments/assets/2c420559-fca8-4ec6-99ee-5a984e281187" />
