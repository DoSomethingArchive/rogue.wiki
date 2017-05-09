#### Outstanding questions
* Performance issues with an infinite event table? 
* Dealing with pre-signup activity (support vs sign up if we want to count it separately -- data team) 
* What is the business logic around messaging (for integration with blink)? An outline of what we understand so far:  
   - When a user signs up
   - When a user submits a post
   - When a post gets reviewed
   - When a post gets a reaction (each reaction? some threshold?) 
* Tracking SMS specific Signup data: SMS Signups may contain different keywords, or may correspond to a Broadcast ID --
 see [gambit](https://github.com/DoSomething/gambit/blob/4.2.1/app/models/Signup.js#L32)
* Tracking Campaign specific Signup data: is there still a need to collect a user's school, or address, like the Phoenix-Ashes Signup Data Form would be used for?
* **Gladiator:** Will the switch to Rogue work the same as for Gambit (due to the proxy endpoints)?
* **Phoenix-Next:** Can (1) disable posting RB to P-A & (2) using RB data from Rogue (Gallery) happen post-launch? (Since P-N uses the proxy endpoints?)
* **Data**:
   - What query parameters are available on the Rogue API to support the mechanisms of periodically getting new data (paginated, timestamps, etc)?
   - How often will we need to get data prior to going live (during periodic scrape period) and when going live? Is it 6 hours, 4 hours ? 
   - Cross application checklist for launch
   - Environments available for testing prior to launch -- are all applications have a Thor instance that is up to date?

#### Common data questions we’ll need to answer: 
* How many RBs did we get yesterday?
* How many users signed up for that campaign?
* Of the X number of users who signed up for this campaign, how many came via mobile and how many came via web?
* Did anyone sign up for this campaign via a partner source?
* What was the reportback rate?
* Did more people reportback via mobile or via web?
* Did a lot of people sign up on web and then report back via mobile or vice versa?
* How does tracking quantity work? 
