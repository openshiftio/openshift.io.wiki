## What is OpenShift.io?
OpenShift.io is a cloud-native development environment for planning, creating, and deploying hybrid cloud services. It provides a full toolchain for development teams, in the cloud, with zero setup and maintenance. And, of course, it make use of plenty of open-source goodness.

## Why is Red Hat doing this?
To ship better software, development teams need a modern, integrated DevOps toolchain. No team should spend weeks configuring and maintaining those tools. OpenShift.io’s pre-integrated toolchain starts teams in minutes with zero install and zero configuration.

## Where do I go with questions and feedback?
First check the [technical FAQ](https://github.com/openshiftio/openshift.io/wiki/FAQ). You can also contact the product team on:
- IRC at #openshiftio on irc.freenode.net
- Mattermost in the #openshiftio channel ([sign up is free](https://chat.openshift.io/signup_user_complete/?id=a63r5u4ubiydjqhxr814syohja))
- If you want a 1:1 feedback session, e-mail openshiftio@redhat.com 


## Current status
Today, OpenShift.io is in active development and pre-beta. There is a waitlist and we are working on slowly provisioning people from the waitlist into the system. Due to the pre-beta nature of the solution and the fact that the SaaS system is being used simultaneously by development and users, we are bringing newly provisioned users through a guided introduction and workshop before giving them full access.

## Can I use OpenShift.io for my critical project?
No. OpenShift.io has bugs that affect site reliability. Please do not upload sensitive data yet.

## What open-source components are found in OpenShift.io?
Components include fabric8, Eclipse Che, Jenkins, Obsidian Toaster, OpenShift, Wildfly, and Bayesian.

## How to get started?
Once your account has been approved, go try the [OpenShift.IO Workshop](https://docs.google.com/document/d/1KsV8oHRe7DYCVCMfVrB2yd3hU4iBi11YI5MyuXoozQw/edit?usp=sharing).


## Most frequently used filters/queries 

1. [ Filter to find issues wherein no labels have been specified](https://github.com/openshiftio/openshift.io/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+no%3Alabel)

[ is:issue is:open no:label  ]
   

2. [Filter to find old issues, created before a certain date](https://github.com/openshiftio/openshift.io/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen++created%3A%3C2017-05-03)

[ is:issue is:open  created:<2017-05-03 ]


3.  [Filter to find issues that do not have Type specified ](https://github.com/openshiftio/openshift.io/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+-label%3Atype%2Ffeature+-label%3Atype%2Fquestion+-label%3Atype%2Fsupport+-label%3Atype%2Fbug+-label%3Atype%2Fepic+-label%3Atype%2Fexperience+-label%3Atype%2Fplanning+-label%3Atype%2Fspike+-label%3Atype%2Ftask+-label%3Atype%2Fuser-story+-label%3Atype%2Fscenario%09+-label%3Atype%2Ffundamental+%09+-label%3Atype%2Fvalue-proposition%09+-label%3Atype%2Fpaper-cuts)  (since Type is a required field in the Triage process)

[is:issue is:open -label:type/feature -label:type/question -label:type/support -label:type/bug -label:type/epic -label:type/experience -label:type/planning -label:type/spike -label:type/task -label:type/user-story -label:type/scenario	 -label:type/fundamental 	 -label:type/value-proposition	 -label:type/paper-cuts ]

4. [Filter to find issues that are team specific (example Analytics team)](https://github.com/openshiftio/openshift.io/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3Ateam%2Fanalytics) (name of the team need to be replaced)

[ is:issue is:open label:team/analytics ]


5. [Filter to list all Severity-1 (urgent) Issues (name of severity need to be replaced) ](https://github.com/openshiftio/openshift.io/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3ASEV1-urgent) (urgent) Issues (name of severity need to be replaced) 

[ is:issue is:open label:SEV1-urgent ]


6.[Filter to review all issues created by a particular person (example Fred)](https://github.com/openshiftio/openshift.io/issues/created_by/fbricon)

[ is:open is:issue author:fbricon ]


7. [Filter to review all issues assigned to a particular person (example Ilya)](https://github.com/openshiftio/openshift.io/issues/assigned/ibuziuk)

[ is:open is:issue assignee:ibuziuk ]

8.[Filter to review all open pull requests ](https://github.com/openshiftio/openshift.io/pulls?utf8=%E2%9C%93&q=state%3Aopen+type%3Apr+)

[ state:open type:pr ]

9.[Filter for all open pull requests that have not been reviewed by the teams](https://github.com/openshiftio/openshift.io/pulls?utf8=%E2%9C%93&q=state%3Aopen+type%3Apr+review%3Anone)

[ state:open type:pr review:none ]


10. [Filter to review issues wherein a particular person has been 'mentioned' (example: Len)](https://github.com/openshiftio/openshift.io/issues/mentioned/ldimaggi)

[ is:open is:issue mentions:ldimaggi ]
