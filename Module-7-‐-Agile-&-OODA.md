Half of the Fortune 500 companies in 2000, do not exist today. This has never happened in modern history.  
MIT believes that modern companies need to change what they are optimizing for, which is not efficiency, but the ability to steer quickly, following the rapidly changing customer landscape.  
  
### John Boyd and the OODA Loop
One component of the Toyota production system and the japanese total quality management was inspired by an American statistician, William Edwards Deming.  
Deming introduced the concept of Plan-Do-Check-Act which is the foundational iteration process that makes the **Kaizen, continuous improvement**, happen.
This cycle was inspired by the OODA loop from US military pilot John Boyd. He studied performance of the F86 compared to the MIG in the Korean was, and concluded that despite the MIG being a much better fighter jet, the kill ratio was 10x better for the F86, mainly because the F86 had hydraulic steering and better visibility, and those 2 factors allowed the pilot to get feedback faster.
This is an innovation compared to Ford's approach to tasks, because **Ford was doing it one time only**, while here it becomes a continuous effort, and moreover, managed by the worker directly.   

In the same way as the OODA loop recognized that you don't need the best plane to win battles, but the one that allowed you to decide and act faster.  
And while the Agile movement also believes in rapid iteration (= faster OODA loops) rather than efficiency, the New Agile envisioned by MIT is all focused on extending the scope of the OODA, which is what DevOps does.  

Chris Pinkham, one of the people who built EC2, stated "**You can't legislate failure, focus on fast detection and response**".
This is the key principle of the OODA loop, applied to life. Failure happens, the key is to speed up the feedback loop, and ideally make it less expensive as possible, so that people and teams learn to avoid it. That's why monitoring is important, and also chaos engineering.
Another way to learn faster is called stigmergy: leaving a trail of what you've learned for others to follow. **Make a quick video, one or 2 minutes, low quality**.
  
**Lean and Agile** are based on the OODA loop, but represent an evolution of it, because Boyd saw it as an individual activity, while Lean and Agile took this mentality to the team, and introduced cross-functional teams with high bandwidth of communication, access to all information, abandoning the principle of need-to-know only, and finally, with a spirit of collaboration and continuous learning.
    
**DevOps** takes this Agile team mentality of collaboration and learning, this time between Dev and Ops, and adds CI/CD, which automatizes the steps to deploy, and that is made possible by the cloud. CI/CD extends the feedback loop not only with the product owner, but with the customer directly, thanks to IoT capabilities that most products have today.    
The principle is to develop an MVP and then evolve it based not only on the feedback from the product owner, but based on the data that the product sends back thanks to its IoT capabilities. i.e. televisions have wifi for that reason, cars have a free SIM installed for that reason. You start receiving the first feedback minutes after the first product starts being used, not years later after focus groups and all those things.  
Apart from the known pros of Agile, the main contra is that **frequent refactoring is needed** as you add features and change the scope of the project. This is not the case for waterfall. So flexibility comes with a price, typically more time and money than waterfall.  
  
### Chaos and Order  
As companies grow in size and time, complexity increases, and most companies manage it by formalizing processes. In highly regulated industries, such as Banks or healthcare, up to 70% of IT costs go for compliance only.  
  
<img width="500" alt="image" src="https://github.com/user-attachments/assets/5d206f77-a62c-43f8-8284-d08a0bf56930" />

This infrastructure causes the most talented and creative employees to leave. This causes the situation to get out of control, with higher complexity and low performers. At this level of chaos, there's such pressure to put rules and regulations in place, that everyone bends to these new rules.  

<img width="500" alt="image" src="https://github.com/user-attachments/assets/020dc3f2-22cf-4aba-9478-1b15159e91ba" />

After that, if the market shifts,the company is unable to react quickly.
  
Netflix has come up with a different solution: let the smart workers manage the complexity: they hired more smart workers instead of putting processes in place. They based on the observation that high performers are 2x more productine in operational work, and 10x more in creative work. So creating high performing teams brings enormous benefits. High performance teams can manage chaos.
High performers want 2 things:  
- a team of high performers  
- freedom to perform  
- (maybe also top of the market salary)  
  
With such teams, you can then be demanding and ask them to manage complexity, without super-imposing processes on them.  
  
Here a short recap of when to prefer Agile or Waterfall:  
<img width="1033" alt="image" src="https://github.com/user-attachments/assets/6fee73b3-87b8-4b69-960e-728a4521c42b" />
  
On process, Harvard thinks that process is actually good for the company, when it evolves and is rediscussed regularly.
Maybe the thing is that people should have the ability to change processes, not that process is bad per se.
On the other side, if you see process as stuff you accumulate in the cellar, as years go by, you can imagine that an older company might accumulate e lot of processes and not all of them are reviewed regularly.
  
Another element is the company's culture: there's nothing you can buy to fix that, you need to empower people down the chain and implement checks to make sure they perform well. You can have great talent and technology, if you have 5 levels of approval to make a decision, you are not Agile.  

Note that **DevOps only work when developers have the skills to do Ops**: check this article for details ([who should write the Terraform?](https://zwischenzugs.com/2022/08/08/who-should-write-the-terraform/)).  
Otherwise all you get is chaos.
  
  
***
***
  
  
### My [Linkedin](https://www.linkedin.com/feed/update/urn:li:activity:7315825141941194752/) post, from Ford to DevOps:  
From Ford to DevOps, trying to get the essence and remove the hype:  
  
- **Ford** (based on Taylor) starts with a defined product in mind (great design thinking, distilling from faster horses to a car!), de-composes and codifies the complex tasks that build it, turning them into specialized, repeatable and measurable ones. This is a one-time exercise, not continuous learning, performed by managers, not workers, at the level of the single step in the process, not end-to-end, but enough to be incredibly successful at the time. 
- Afred **Sloan** adds some basic communication with the customer. 
- **Lean** manufacturing (based on Toyota and Deming) introduces continuous learning to the factory floor, to the workers, adds systems thinking, or a end-to-end view of the production process. So it pushes thinking and collaboration down in the hierarchy. 
- **Agile** and **DevOps** try to migrate Lean from building hardware to building software: develop the product in small batches (sprints or CI/CD) and after each one, get feedback from the customer (product owner or IoT, data from the product itself). DevOps corrects a major error in Agile, identifying the end-to-end process as from requirement to deployment (as opposed to requirement to developement). 
 
I've started assuming that DevOps is better than Ford, because everything can only get better with time.
However, the more I read about those methods, the more I see that:

1 - the principles are always the same, only the available technology is different:
 - **Design thinking** = listen to the customer
 - **Systems thinking** = look at the end-to-end process
 - **Fast OODA loops and continuous learning** = monitoring and minimizing slow dependencies
 - **Intense cross-functional collaboration** = put different functions in the same room as much as needed, with clear ownership and decision power on that process

2 - the method was not the point:
the reasons why Ford, Toyota, Amazon and Netflix succeeded, was maybe not caused by the methods, but by having enough people in the company, at all levels, with the right skills and the right talent to solve the problem they were facing.
Systems thinking, continuous learning and cross-functional teams were common to all of these, and yes, Ford was probably using most of them 100 years ago, before they were called like this.

So what can I do? 
Build what I care about, what is in my reach and has value for the company, for me, for my team, for my community; search for the same, done by others. And maybe one in 100 will spark some fire. Otherwise, don't blame others if they don't do what I'm not doing in the first place.



