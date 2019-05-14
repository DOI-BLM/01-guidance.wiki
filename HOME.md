Welcome to the GitHub guidance wiki for BLM! This is the jump-off point for all guidance related to software development in the BLM where GitHub will be used as the version control system and/or for developers to "socialize".  Note that the main GitHub DOI repository can be found at https://github.com/usinterior/.  The main BLM repository can be found at [https://github.com/DOI-BLM](https://github.com/DOI-BLM).

***

**Background: Why is Github needed within BLM?**  

***

In addition to previous policies on [Paperwork Elimination](https://www.whitehouse.gov/omb/fedreg_gpea2), Transparency and Open Government [M-09-12](https://www.whitehouse.gov/sites/whitehouse.gov/files/omb/memoranda/2009/m09-12.pdf) and [M-10-06](https://www.treasury.gov/open/Documents/m10-06.pdf), and [Guidance for Third Party Application Use](https://obamawhitehouse.archives.gov/sites/default/files/omb/assets/memoranda_2010/m10-23.pdf), the following more recent policies prescribe direction to be followed with regard to websites, digital services and application code:  [Policies for Federal Agency Public Websites and Digital Services M-17-06](https://www.whitehouse.gov/sites/whitehouse.gov/files/omb/memoranda/2017/m-17-06.pdf) and [Federal Source Code policy M-16-21](https://code.gov/#/policy-guide/policy/introduction).  These prescribe that all Government websites and digital services shall be open and searchable.  They also prescribe that if it is determined that custom-built software needs to be written, making the code available as open-source software (OSS) must be considered to perpetuate both transparency and Government-wide code reuse.  These policies include provisions requiring agencies to start storing new code and code inventories on [Code.gov](https://code.gov/#/).  

It is our hope that by releasing as much of BLM's source code as possible to GitHub, we can share and learn with other agencies and individuals everywhere, whether working in Government, or not.  This is consistent with the true spirit of open source software development and open government. [Here](
https://www.wired.com/2013/01/hack-the-government/) is an example of a real-world example (though simple) of how Joe Q-public found and fixed an issue with a Government Agency file posted on Github via a merged pull request.  

Finally, even if no one ever uses BLM's code, making the code open source helps government to implement good code management and being better situated to deal with vendor turnover.  If the code is public, federal project teams can see the code on a regular basis and check for pragmatic prose.  As vendors transition, the code will be complete in one place and contract transition issues will be lessened.  Finally, as BLM moves to more modern practices such as writing software-as-a-service, employing microservices and containerization, and moving towards more DevOps [including 12Factor.Net principles](https://12factor.net/), BLM needs to have one source of the truth, particularly with the new policy to move towards code being available via [code.gov](https://code.gov/).
***
**Getting Started**
***
Accounts in Github are free and personal.  If you don't already have a personal account, it is recommended that your account username be your BLM username followed by a hyphen, followed by lowercase "blm". For example: "jdoe-blm".

Once you have an account, associate your official BLM email address with your GitHub account.  This can be done by using either your existing or newly-created account.  Be sure your official email address is public.  Also, when taking any web-based actions on GitHub, make sure your primary email address is set to your official BLM email address (username@blm.gov).  

Once your account is created, users are encouraged to use both two-factor (2FA) authentication and use SSH Keys when using GitHub to enhance security.  See [here](https://help.github.com/articles/securing-your-account-with-two-factor-authentication-2fa/) for how to turn on 2FA, and [here](https://help.github.com/articles/connecting-to-github-with-ssh/) for implementing SSH keys.

**Join the BLM Organization on GitHub**  

Once you have a GitHub account, send an email to blm_github_admin@blm.gov and request to join the BLM organization, which can be found at [https://github.com/DOI-BLM](https://github.com/DOI-BLM).  Include your GitHub account name - especially when your account does not match your BLM username.  Once your organization administrator approves your membership, he/she will invite you to join the BLM organization.  Once you have accepted the invitation, publicize your membership [as follows](https://help.github.com/articles/publicizing-or-hiding-organization-membership/).  

The exact **publication process** is being created and is the responsibility of the organization releasing code.  GSA and their Chief Technology Office (CTO) is leading an effort [to be published here](https://open.gsa.gov/oss-policy/) with Security and Acquisition IT Offices in developing an automated code scan and release process to be published on GSA’s open source policy repository with further instructions for use.  The US Digital Service is also working on overarching Government publishing policies.  

Realize that all useage of the DOI-BLM organization is subject to this [Code of Conduct](https://github.com/DOI-BLM/01-guidance/blob/master/CODE_OF_CONDUCT.md).
  
**Join the Government Organization on GitHub**

Another good idea once that’s done is to join the GitHub Government organization by pointing your favorite browser to https://government-community.githubapp.com. You should be automatically added to this organization and can head to https://github.com/government at any time to get started. If you’re having issues joining the community, email government@github.com.  More information can be found [here](https://github.com/government/welcome).

***
**How does GitHub work?**
***
Training on the use of Github is beyond the scope of this set of guidance, however, more info can be found on the [official GitHub Youtube channel](https://www.youtube.com/githubguides) and the [official DigitalGov YouTube channel] (https://www.youtube.com/channel/UC5V8jrK77-8gsa9RL_taG9A).  [DigitalGov University](https://www.digitalgov.gov/digitalgov-university/) is also a good resource.
***

***
**Code Repository Management**
***
It is crucial that BLM keeps their home repository/organization clean and preened, whereby old code that is end-of-life and/or no longer used will be taken down.  In these cases, the BLM Github administration team will work with the code sponsors/owners to decide whether or not code should continue to be hosted.  In those cases where the code is to be taken down, it shall be archived pursuant to the [official GitHub instructions to archive repositories](https://help.github.com/en/articles/archiving-repositories).  A descriptive note shall be added in the project description field at the top of the page before/while doing the archiving.  It should also be noted that any and all code that is part of a system(s) that are considered "investments" (see Capitol Planning and Investment Control - CPIC for definitions of what constitutes an investment) shall be properly decommissioned according to those policies [Click here for BLM CPIC policies](https://sites.google.com/a/blm.gov/wo800im/policies) and [here for DOI CPIC policies] (https://www.doi.gov/ocio/policy-mgmt-support/capital-planning-and-investment-control) .  All [DOI](https://sites.google.com/a/ios.doi.gov/services-ocio/home/records-management) and [BLM](https://blmspace.blm.doi.net/wo/BLMrec/default.aspx) records management policies and procedures shall also be taken into consideration. 
***

**Other Guidance**  
***
[Privacy Impact Assessment](http://www.doi.gov/ocio/information_assurance/privacy/upload/GitHub-Adapted-PIA.pdf) - Department of Interior Adapted Privacy Impact Assessment for GitHub  
  
[Terms Of Service](https://help.github.com/articles/amendment-to-github-terms-of-service-applicable-to-u-s-federal-government-users/) - Agreement between GitHub, Inc. and U.S. federal government users 

[BLM Source Code Policy](https://github.com/DOI-BLM/01-guidance/wiki/BLM-Source-Code-Policy) - Based on Consumer Financial Protection Bureau (CFPB) Source Code Policy
  
[BLM GitHub Code of Conduct](https://github.com/DOI-BLM/01-guidance/blob/master/CODE_OF_CONDUCT.md) - This Code of Conduct is distributed under a Creative Commons Attribution-ShareAlike license

[18F Source Code Policy](https://github.com/18F/open-source-policy/blob/master/policy.md) - GSA/18F Github repository for their open source policy

[Code Review Guidelines](https://github.com/DOI-BLM/01-guidance/wiki/BLM-Code-Review-Guidelines) - Based on Consumer Financial Protection Bureau (CFPB) Code Review Guidelines  

[Government Best Practices for open source using GitHub from 18f](https://www.digitalgov.gov/2013/11/06/github-for-government/)  

[Government best practices](http://government.github.io/best-practices/) - Note this is for Governmental entities of any size (national/federal, state, local, and municipal) and for any country

[Repository Naming Standards](https://github.com/DOI-BLM/01-guidance/wiki/Repository-Naming-Standards)

[Notes on GitHub and FedRamp](https://github.com/government/best-practices/issues/35) - Government account required for access