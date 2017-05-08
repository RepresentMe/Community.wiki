Here's the quick & dirty overview of the Represent roadmap, and how the key parts fit together. 

* **Chatbot**: light weight, easy to use. Occasionally opens a [webview](https://developers.facebook.com/docs/messenger-platform/webview) to show additional content (currently from **ReactLite**)
* **ReactLite**: quick, dirty, stable to get through elections and to reactnext -- to be replaced with reactNext asap
* **ReactNext**: rebuilt version of Angular front-end or Represent, but focused on simplicity and user journeys
* **Angular**: monolithic and a bit clunky, does too much for too many people
* **Citizens' Advisory Parliament**: a set of tools developed on Represent platform to run a nationwide open version of the National Parliament, allowing anyone to vote on the issues going through the House of Commons. 

# Chatbot
Target users:

# ReactLite -- [repo](https://github.com/RepresentMe/ReactLite) / [https://open.represent.me/](https://open.represent.me/)
Target users:
Only what is required to place widgets in media / blogs, and support functionality in chatbot
* og tags, sharing
* join group widget
* follow user widget

# ReactNext
Target users: Everyone
**GOAL:** rebuild **Angular** front end in react
1. Surveys
    * survey builder
    * surveys
    * duplicate surveys
1. Account mgmt
1. Topics
1. Groups
1. People
1. Local



# Angular -- [https://app.represent.me/](https://app.represent.me/)
Target users: group admins, people who want access to data
* bug fixes
* will be retired as we migrated over to **ReactNext**

# Citizens' Advisory Parliament
This is.. 

It will need some custom tools developing
* Suggest questions for bills, tag, vote on importance
* Summarise & find relevant links for bills
* Legal document voting