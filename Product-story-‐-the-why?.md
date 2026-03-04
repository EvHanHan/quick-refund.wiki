# Quick Navan refund - How I want to solve small but itchy problems 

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

**Feb 22, 2026**

I had lunch with an intern. Ask him to solve it. He gives me something that works 80% in one afternoon. I first tested. It was cool. 


**Feb 23, 2026**

I started to take over and start to develop more stuff. https://github.com/EvHanHan/quick-refund/releases
Had David look at the code. He told me it was not really secure to store the password like this so we decided to move the login process directly to the providers page. 
over the weekend, he implemented the reimbursement of Navigo and also Free mobile  
I got another idea about adding a shareable link directly in the product so that users can easily share with our colleagues. 
I learned about how to create a Git repo push command version in it, and also how to create releases where I can track the download. 
I also did some work on the UI. We simplified a lot of the UI and I even ask Codex to generate the icons.  I had a feeling that literally everything can be done by a prompt. 


The next step it's put my product hat on and really start to grow the users and to do marketing work on that.The first goal is to have all the dataiku French employees use the extension. 


Today I acquired 2 to 3 users. I think it's very important to onboard users at the beginning manually. It's not enough just sending them a link and expecting they can install it themselves.  the moment that you already know there's a value is that they see their invoice get downloaded and submitted into Navan. I feel I have to go through this process with the user at least at the beginning. This reminds me of what Slack does: what is the critical number in different teams to reach the fire. Maybe right now it's time to reach out to different teams to have one or two people in different teams to try it out and then they can share with close colleagues. 


Next step: Talk about it for every person I meet in  the company and make sure they install the extension.

