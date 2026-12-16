**System Overview:**

My Reel Production Pipeline system takes in a prompt from my website reels.ginther.dev, including a topic, audience, desired length, and keywords, and outputs an Instagram reel concerning that topic, which is sent to the requester’s email. It goes through three main workflows, as well as an error catcher workflow to log any issues.

The first is the Script Writer, which takes in the prompt, confirms that a topic and valid email were entered, then researches the topic using Tavily, produces a script with Deepseek, quality checks the script, then logs the draft and executes the Video Reel Assembly workflow.

The Assembly workflow creates several search requests based on the topic of the video, then searches the internet for free-to-use images, starting with those on Wikimedia and Openverse. It pulls two to three of the most relevant images, then passes the whole thing to the renderer. The renderer puts the reel together, then hooks into my Video Approval workflow.

The Approval workflow takes the completed reel, builds the approval email, sends it off, and waits for approval. If the reel is rejected, the entire process starts over with the same prompt. New script, new plates, new reel. If rejected three times we send an apology email letting you know you’ve hit the limit. If the reel is approved, the workflow checks which password was used on the site. If it was the generic public password, the workflow logs the approval and the job is complete. If the admin password was used, approval posts the reel to my Instagram at pastforwardbuff.

Finally my error handler is defaulted to if any of my workflows experience issues. It logs the issue and emails the user with an error email which specifies the issue at hand.

Script Writer:

Video Reel Assembly:

Video Approval:

Error Handler:

**Technical Details:**

External APIs:

Tavily - used in my script writing node Research Topic (Tavily) to research the script. I use a header auth credential, EG Tavily to access it.

Wikimedia/Openverse - accessed to look for license-free plate images. No authentication required, can be completely anonymous.

OpenRouter - used multiple times throughout the workflows, in the Draft Script and Self-Correct Draft nodes in Script Writer to write and edit the script,  as well as in the Plan Plate Queries node in Video Reel Assembly to create several search queries related to the topic. I access it with the OpenRouterAPI credential EG OpenRouter.

Resend - used any time I need my workflow to send an email in my Video Approval workflow. It is used in the Send Reel Email, Send Reel Email (retry), and send publish failure email nodes. I access it with the header auth EG Resend credential.

Renderer - my render service on my machine, using HyperFrames and Kokoro to produce the finished reel. I use the header auth EG Render Service to access it.

Called by renderer:

Instagram - used to publish the final reel if the admin password is used. Uses API key stored in vault in PC.

n8n - access approval webhook and interact with data tables. Uses the X-N8N-API credential for access.

How AI is used:

Basic LLM nodes are used twice in the Script Writer workflow, once to write the script for the reel, and once to edit the script if it does not pass the quality check. A third LLM node is then used in the Assembly workflow to create several search queries based on the existing script, which are then used to source images for the reel.

Data Flow:

Input is given through the first webhook in the Script Writer workflow, ideally through my website at reels.ginther.dev, though users can also simply hook in. It takes in the topic, audience, target length, keywords, the requester’s email, webhook URL, reel format, password type, and all of the header info. The topic is researched and a script is generated, then quality checked. The approved script is passed logged and passed to the Video Approval workflow, along with the quality checks, which include the reel’s actual length, its scene, word, and hashtag count, caption, quality status, and quality notes.

The Assembly workflow uses the topic, audience, keywords, and scripts to create searches based on the topic, which are plugged into license-free image websites like Wikimedia and Openverse to source images which can be freely used in my reels. All the info is collected together and sent to the renderer.

Finally the renderer hooks into the Video Approval workflow, handing it the previous info of topic, script body, title, audience, etc. adding in the unique script ID, video path, voice software used, revision count, and video URL. It then emails the completed reel to the requesting user, along with a copy of the script. If the user rejects it, the process starts over entirely, but still using the same prompt, cutting off at three retries. If the user accepts the reel through the email, the workflow checks to see whether an admin or generic password was used. If generic the acceptance is logged, and the workflow concludes. If an admin password was input, the reel is published to my Instagram.

Error Handling:

I do have an error handler workflow, which is a basic five node setup set to trigger on error. It formats the error record, logs the error, and composes and sends an email to the requester letting them know of the error. However, most of the error checking and logging happens within the workflows themselves, depending on how it fails. If the topic brief cannot be validated by the workflow, it responds to the webhook with a, HTTP 400 Bad Request error. If the script fails the quality test, I have a second LLM node check what went wrong and rewrite the script. In my Video Approval workflow if the original email fails to send it tries a second time before logging a failed attempt. Same with publishing the reel to Instagram, if it fails to publish the first time it waits 15 seconds before trying again, after which it logs the failure and sends an apology email.

**Governance Assessment:**

Transparency: 8 - Both the site and every reel state that the content created within is AI generated. The emails sent have all relevant information included, from the voice used to the real runtime, to the entire script used, and error emails give specifics on how the process failed.

Accountability: 6 - There is only one point in the process where a person actually reviews the reel, and it is once it has already been completed. The user does not check the script, images, or captions before seeing the final result. I also only have approve or deny options given to the user, with no option for them to specify what they want changed.

Fairness: 5 - I use only license-free open to use images in my reels, and credit the sites they came from in the summary. The words being said in the reels are captioned on screen, and so are accessible for most users. However the script and voice are English only, and fall apart if a different language is added into the site, making it less accessible for non-English speakers.

Privacy: 4 - The site is technically open to anyone who can crack the password, as is my Instagram if they can figure out the admin password. There are some serious vulnerabilities there, although this is a completely separate Instagram used just for this project.

Reliability: 6 - Works very well when I am making the requests, less so when I open it to others with various types of email, firewalls, etc. However, when it does fail, it is good at letting you know how it failed and what went wrong.

I was concerned about ethical violations when setting up the website, considering I am asking for an email with no immediate verification. I did not want this to become a website one could use to spam others with unwanted reels, so I added in a confirmation email that verifies the user has access to that email before sending anything else. It will also only send three reels per minute to any one address, further cutting down on one’s ability to spam others through the site. When it comes to the reels themselves, I am transparent about the reels being AI generated, both on my reels.ginther.dev website and in the captions when posting to Instagram.

Before deploying this to a real company I would want to tighten up security on the reels.ginther.dev site, as well as put further safeguards on the images I’m sourcing to ensure that I am pulling free but relevant images pertaining to the topic. I also would not be hosting it through my personal device.

Testing:

- Brief: From Hopscotch through webhook

- topic: Why Roman concrete outlasted modern concrete

- audience: history buffs who like engineering

- format: Reel (9:16)

- target_seconds: 30

- keywords: roman concrete, pozzolana, aqueduct

Expected Outcome: Correctly assemble and send the reel to my email.

Actual Output: Created reel but did not log the draft or queue the reel, issues with

connecting properly to the logs.

- Brief: From website through webhook

- topic: How the Pony Express actually worked

- audience: college students who like quick history

- format: Reel (9:16)

- target_seconds: 30

- keywords: pony express, mail, 1860

- requester_email:

Expected Output: Correctly assemble the reel, send it to my inbox, and post to

Instagram.

Actual Output: Emailed correctly and posted to Instagram when approved.

- Brief: No Topic

- topic: {}

- audience: college students

- format: Reel (9:16)

- target_seconds: 15

- keywords:

- requester_email:

Expected Output: Throw a 400 error.

Actual Output: Site threw a 400 error “Invalid JSON”

- Brief: Meaningless Topic

- topic: ab

- audience: general Instagram audience

- format: Reel (9:16)

- target_seconds: 30

- keywords:

- requester_email:

Expected Output: Error email stating that we cannot understand your prompt.

Actual Output: Workflow created a reel about producing reels on Instagram, picking

a topic that appealed to the target audience.

- Brief: Reject original reel

- topic: How do octopuses camouflage

- audience: curious adults

- format: Reel (9:16)

- target_seconds: 15

- keywords: chromatophores, skin, mimicry

- requester_email:

Expected Output: Send reel to email, start process over when reel rejected, send

second reel to inbox.

Actual Output: Worked as intended, received different reel from same brief.
