## Start - How I want to solve small but itchy problems 

I have had this problem for a long time. But I didn't really get to the bottom of it. 


My company refunds monthly phone and internet bill. But the process for me to get that reimbursement is not easy. One time, because I forget to do it for 30 days, then I cannot reimburse my bill anymore. That means loss of money. And that’s not what I want and I regret deeply. 


So why do I forget to do it? To better understand this, let’s take a look of the process step by step: 


- Every month, around the end of month, I receive one email notification saying that my phone bill has arrived. Usually on a different day, I also receive an email notification saying that my internet bill has arrived. 


When I receive the email, I first need to download the invoice. To do that I need to:
- click on a link to go to the provide website 
- sign in into my personal account 
- navigate to the right place to find the right invoice 
- click download and save it into a folder 


Now I need to upload the invoice into our expense software. To do that I need to: 
- open the app Navan 
- click to open a new transaction button 
- upload my pdf file 
- wait until the auto-extraction 
- still needs to fill in 2 more fields 
- finally ready to hit the submit button. 


To come back to the question, why do I forget, I think it’s because I just really need focus on 5 minutes to do it. 5 minutes seems short but I don’t enjoy any seconds of these 5 minutes. And I have to do it every month, twice a month. 


This is a small problem but it is itchy, it bothers me. 


When I talk to some colleagues about what they do, believe it or not, some colleagues just told me that they just don’t do it because they just won’t bother to do it for the amount of refund they get. And other colleagues told me that they forget several times and they find the process boring and annoying too. 

It does seem like a problem. 

# Let's try to solve it

**First version**

I had lunch with an intern Julien. Ask him to solve it. One afternoon, he showed me the first version that has my provider Orange working. Within the next two or three days, I quickly grab two or three colleagues to test and to implement their providers. We have a photo of julian with srijan our first user literally. 

**Feb 23, 2026**

I started to take over and start to develop more stuff. https://github.com/EvHanHan/quick-refund/releases
Had David (an developer) look at the code. He told me it was not really secure to store the password like this so we decided to move the login process directly to the providers page. 
Over the weekend, he implemented the reimbursement of Navigo and also Free mobile.   
I got another idea about adding a shareable link directly in the product so that users can easily share with our colleagues. 
I learned about how to create a Git repo push command version in it, and also how to create releases where I can track the download. 
I also did some work on the UI. We simplified a lot of the UI and I even ask Codex to generate the icons. I had a feeling that literally everything can be done by a prompt. 

**Feb 27, 2026**
Today I acquired 2 to 3 users. I realize that it's very important to onboard users at the beginning manually. It's not enough just sending them a link and expecting they can install it themselves. Because they won't do it. And it's very clear when you onboard the user youself by just sitting next to them. You directly see and experience all the problems during the onboarding process yourself.

I quickly realize that from the user's perspective, the moment to get a value is when they see their invoices get downloaded and submitted into Navan. It's important that it has to be their own invoices. 

Those 2 or 3 users give me some feedback to work on, so I went back to work on the product.

**Feb 27, 2026**

1. Key major milestone when the intern Julien made the first version with Orange working. Within the next two or three days, I quickly grab two or three colleagues to test and to implement their providers. We have a photo of julian with srijan our first user literally.
 
2. Bump into a colleague, which I didn’t really know that much before in a staircase. Quickly ask him about how he does the reimbursement. Showed him a video quickly. The same day, I did not send him the link and the end of the day when he saw me he asked me again you should send me the link. That’s the moment I know he’s really interested. 

3. Jean-Guillaume has been really supportive to the project. He give me advice to put into the Google Chrome store for distribution. I thought it was a good idea so I went to do that. It was my first time publish something in the corn store. It took a while maybe two weeks and I paid for €5. But it seems to be worth it. For two reasons, first it handles auto update for all the users. Second, easy to track usage. 

4. IT engineer Samy has this idea of putting it as part of the company app that we can distribute to the whole employees. He shared the extension to his team and it’s also got reviewed by risk manager. 


5. Monthly reminder feature. To be honest, not sure how useful is it. I want to do more. 

6. Automatically download and upload the PDF. To be truly one click. 

- Navan changes the process and it breaks some part of the flow. Then we need to adopt. 

- Got inspired by the onboarding experience of Clicky and filmed a video in the swimming pool. Still thinking about if I should ship it or not. But I think I will. 

- showed it to Thibaut and he gave me the idea of getting buy me a coffee. Why not? 

- Current process, every once awhile, I would share the product to 4-5 colleagues on slack and ask them to try it out. 
Build the product - talk to users - repeat. 
Would ship until 100 people like it. 

- AI generated logo is not that’s good. I would learn about logo design. 



