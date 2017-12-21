1. Filter to find issues wherein no labels have been specified

```
[ is:issue is:open no:label  ]

```

[See directly](https://github.com/openshiftio/openshift.io/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+no%3Alabel)


2. Filter to find old issues, created before a certain date

```
[ is:issue is:open  created:<2017-05-03 ]

```
[See
directly](https://github.com/openshiftio/openshift.io/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen++created%3A%3C2017-05-03)

3.  Filter to find issues that do not have Type specified  (since Type is a required field in the Triage process)

```
[is:issue is:open -label:type/feature -label:type/question -label:type/support -label:type/bug -label:type/epic -label:type/experience -label:type/planning -label:type/spike -label:type/task -label:type/user-story -label:type/scenario	 -label:type/fundamental 	 -label:type/value-proposition	 -label:type/paper-cuts ]

```
[See
directly](https://github.com/openshiftio/openshift.io/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+-label%3Atype%2Ffeature+-label%3Atype%2Fquestion+-label%3Atype%2Fsupport+-label%3Atype%2Fbug+-label%3Atype%2Fepic+-label%3Atype%2Fexperience+-label%3Atype%2Fplanning+-label%3Atype%2Fspike+-label%3Atype%2Ftask+-label%3Atype%2Fuser-story+-label%3Atype%2Fscenario%09+-label%3Atype%2Ffundamental+%09+-label%3Atype%2Fvalue-proposition%09+-label%3Atype%2Fpaper-cuts)




4.  Filter to find issues that are team specific (example Analytics team) (name of the team need to be replaced)


```
[is:issue is:open label:team/analytics]

```
[See
directly](https://github.com/openshiftio/openshift.io/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3Ateam%2Fanalytics)




5. Filter to list all Severity-1 (urgent) Issues (name of severity need to be replaced) 


```
[is:issue is:open label:SEV1-urgent]

```
[See
directly](https://github.com/openshiftio/openshift.io/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3ASEV1-urgent)



6. Filter to review all issues created by a particular person (example Fred)

```
[ is:open is:issue author:fbricon]

```
[See
directly](https://github.com/openshiftio/openshift.io/issues/created_by/fbricon)

7. Filter to review all issues assigned to a particular person (example Ilya)


```
[is:open is:issue assignee:ibuziuk]

```
[See
directly](https://github.com/openshiftio/openshift.io/issues/assigned/ibuziuk)


8. Filter to review all open pull requests 

```
[state:open type:pr]

```
[See
directly](https://github.com/openshiftio/openshift.io/pulls?utf8=%E2%9C%93&q=state%3Aopen+type%3Apr+)


9. Filter for all open pull requests that have not been reviewed by the teams


```
[state:open type:pr review:none]

```
[See
directly](https://github.com/openshiftio/openshift.io/pulls?utf8=%E2%9C%93&q=state%3Aopen+type%3Apr+review%3Anone)

10. Filter to review issues wherein a particular person has been 'mentioned' (example: Len)

```
[is:open is:issue mentions:ldimaggi]

```
[See
directly](https://github.com/openshiftio/openshift.io/issues/mentioned/ldimaggi)










