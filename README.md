# BACKEND SECURITY 
We will be using STRIDE to spot what can go wrong in an application during design times and OWASP Top 10 web vulnarabilities that developers most often release into live apps 
## Objective of the project
 1. Threat modeling with STRIDE ansd OWSAP
 2. XSS,SQL Injection and denial of Service
 3. Input Validation with Zod
 4. Session, Tokens, and OAuth 
 5. Rate Limit Algorithm 
 6. Throtting

 ## Introduction
 Thinking like a security minded developer with STRIDE & OWSASP
 Predicting how hackers can break into our apps
 ### What we will learn
    STRIDE for design-time thinking
    OWASP Top 10 for runtime reality => Shared language to recognize what could go wrong once our apps are live

    Now imagine we are having an app called
    
#### QUICK BITE 
So this application connects customers and drivers(delivers)
Under this we could look for potential threats building our app under the following princples

With the checklist.
S - Spoofing  => Someone pretending to be someone else.
T - Tampering => Someone altering data they shouldn't 
R - Repudation => Someone do something and deny it later
I - Information Disclosure => Someone could pirate data leak out
D - Denial of Service => Someone stops the app from working 
E - Evaluation of Previlages => Someone get power they shouldn't have 

##### Potential Threat Modeling
Potential Threat 1: 
Tousands of fake orders slows down the app to a crawl
STRIDE: Denial of service
WHY: A flood of servise that overwhelms the app

Potential Threat 2:
A driver marks an order delived and later insist they didn't
STRIDE: Repudation
WHY: The driver did something and denies they didn't

Potential Threat 3:
A driver discivers an admin dashboard password and could see all current orders
STRIDE: Evaluation of Previlages
WHY: The driver access the admin page 

Potential Threat 4:
Customer changes an order ID in the URL and views another persons recipt
STRIDE:Spoofing 
WHY: That's like pretending to be someone you are not

Potential Threat 5:
An error message prints the customers full address to the browser
STRIDE: Information Disclosure
WHY: Revealing the customers sensitive information

Potential Threat 6:
A customer edits their total price to $0.30 from $5.0 before checkout.
STRIDE: Tampering
WHY: Altering with information 



