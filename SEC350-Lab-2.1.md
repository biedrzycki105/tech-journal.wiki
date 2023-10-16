## Summary
Time is not recorded consistently across all of our systems. Without this data it is very hard to develop a cohesive timeline for events that span multiple log sources and multiple time zones. We are going to fix this.

## Step-by-step
* Synchronize rsyslog
  * Edit /etc/rsyslog.conf file by commenting out the line that declares the rule regarding timestamp formatting
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/15e17733-59aa-42f7-894d-90927711ea2d)
  * Apply this change to web01, log01 and rw01


## Deliverables
### Deliverable 1
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/b4216a82-412a-4e04-acd1-6edd1af56811)
### Deliverable 2
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/08341a95-c42a-4f5d-8fd1-2b609b307366)
### Deliverable 3
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/70c3c5b5-b2a7-4374-95ef-7404246240fa)