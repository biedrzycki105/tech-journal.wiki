## Summary
## Lab
* Last week, during an exploit demonstration, we performed a hydra attack against the samwise account on cupcake. This week, we will extend this sort of informed guessing attack against another target.  Trying to acquire easy to guess usernames/passwords is often the first step in the exploitation stage.  This is different from brute-force attempts which can be very processor-intensive, take a very long time and may not yield results.

**Scenario**
* 10.0.5.21 has a listing of bios that can in turn be used in information gathering.  If successful you can gain access to hidden resources and possibly a login or two.

**NSLookup**
* Remember, that trick of using a specific DNS server (the one on shire), to lookup a hostname or reverse lookup an IP address?  The host we are interested in has the IP of 10.0.5.21.  Use nslookup or another comment to determine the actual hostname of the system as provided by DNS.

### Deliverable 1
* Provide a screenshot that shows the lookup and reported hostname.
  * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/5658da37-fdea-49a3-81fc-bbbe7526e854)

**Password Guessing**
* Running some quicker tests to try and uncover a few accounts that may be using easy-to-guess passwords may provide a simple initial foothold.  We will come back to other password-cracking techniques later in the exploit stage - as many of them are more beneficial once you have some access to the systems.

**Hacking the Shire Staff**

**Wordlists and Dictionaries**

* Password-guessing tools use wordlists/dictionaries to test combinations of usernames and passwords. Many files are available to download but crawling websites is a useful way to gather words/usernames that may be uniquely associated with a particular organization.

**cewl**
* The Custom Wordlist Generator(cewl) included in Kali, crawls websites and creates a custom wordlist.  Spend some time reading the man page.  You will need to play with the depth flag to single out a member's biography. Cewl has some issues and we will work through them as they appear.

* Use cewl to create a custom wordlist for the shire bio pages of Frodo, Pippin, Bilbo and Samwise from http://10.0.5.21/bios 
* Make sure you crawl the full page as opposed to the shortened version.

* In the interest of time, we will be making a small list.  To do so:
  * Pay attention to unique/interesting words
  * Passwords will come from Proper Nouns on the bio pages
  * Create a separate wordlist for each staff member member
  * Create a smaller variant of the original where you've trimmed out words that will not likely be a password. 
  * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/d34cd4dc-1d3c-4856-aa36-58013d1d588b)
```
cewl http://10.0.5.21/bios/pippin -d 1 | grep '[A-Z]' >> pippin.small.txt
cewl http://10.0.5.21/bios/samwise -d 1 | grep '[A-Z]' >> samwise.small.txt
cewl http://10.0.5.21/bios/pippin -d 1 | grep '[A-Z]' >> bilbo.small.txt
cewl http://10.0.5.21/bios/fordo -d 1 | grep '[A-Z]' >> frodo.small.txt
```

**Mangling the Wordlist**
* Making variants of your list of plaintext words is useful.  Cagey users want an easy to remember password but they also want to obfuscate it just a bit to feel secure.

**rsmangler**
* rsmangler is a tool that takes wordlists and "mangles" them by adding, leet speak, numbers, years, mix case, special characters and various other flags.

* Read the man page for rsmangler: Note that switches disable certain "mangles"
Select the 4-5 most unique words for each of the target users (so, create 4 lists total)
Run rsmangler on each list - in the interest of time

  * Password sizes will range from 9-12 characters (use min/max)
  * Ideally, you should have a list under 1,500 entries
  * The linux "wc" command (aka word count) can show you how many lines are in a file
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/fd5a47ad-f3a4-4b94-962d-d4f1875fa971)
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/5bd1efbc-f580-46b5-b694-2f82e0e67bf4)
  * Record the command you used
  * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/1b5037bf-14e1-4842-8248-597f40a072b4)


**Note:**  the list to be mangled needs to have a newline at the bottom of it.  When you look at it in nano, make sure there is a line after the last word.

**Password Guessing**

**Target Server: 10.0.5.21**
### Deliverable 2
* Using what you have during the reconnaissance modules, run a scan to determine any listening tcp services to include the service versions. Provide a screenshot of both your command and results.
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/988a0c74-752f-4340-a0f2-f008e98b2ea1)


### Deliverable 3
* Let's see if we can get a little more information on your website such as hidden directories. Research the dirb command and run it against the webserver.  Turn off recursion.   Provide a screenshot of anything secret you've found.
  * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/de91ad1f-f5ce-41d8-80d9-db74f44860cd)
  * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/97c2f7c8-134f-4863-a8c6-b54f4ac46ad5)
  * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/06617b89-0c8a-44bf-80d8-4e650aafc734)
  * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/e4e0c343-c605-4c3d-8e3b-0302eceab3be)

### Deliverable 4
* Provide a screenshot that displays a prompt when attempting to access a protected directory.
  * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/97c2f7c8-134f-4863-a8c6-b54f4ac46ad5)

* Kali has multiple tools to script password guessing logins. Medusa, ncrack and hydra are all options. Take a few minutes to assess all three tools and pick one.  Feel free to try another tool, though hydra should work for this lab (tested and verified).

**Cracking the http password**

* The usernames for our http password protected case will be just the first names for our characters. Such as samwise, pippen, bilbo and frodo.

* Start with one of the group member's output lists from rsmangler to try and guess passwords on the target server.

* Hydra will give you a false positive if you fail to terminate the protected directory with a /  **Make sure to test positives with a browser navigating to the the actual site.**

**Repeat to get at least 3 out of 4 of the listed staff!**

### Deliverable 5
* For at least 3 shire staff, bypass authentication on the protected directory using the tool of your choice. Provide screenshot(s) showing the tool execution and the guessed password. (Make sure you validate all of these work)
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/c67afe2c-a663-4047-b012-ced74bd31643)
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/3e644f9e-0949-4774-9606-ebe78ee6aa89)
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/fdc42242-19db-4412-9548-ab7341aa4aa0)
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/41e628e4-524d-4bc0-9172-70878447188a)
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/8d9f3eff-8aa2-4436-b895-9e8b0e34c0b7)





**Brute Forcing System Accounts**

Brute-forcing web logins can be much faster than some other services.  SSH, for example, will often tear-down sessions after 3 failed logins which can slow down password guessing attacks.

The target server also has SSH login accounts for the same staff members though their names are formatted first.lastname. (pippin is a nickname (not a first name) and wouldn't be used)

### Deliverable 6
* Submit screenshots of your tool of choice reporting successful ssh password guesses of at least 3 member's linux accounts.