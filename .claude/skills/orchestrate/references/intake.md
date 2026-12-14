# Intake message (one message, then work)

```
PLAN (mode: cook|sprint)
 1. <packet> (<model>) ... parallel with 2
 2. <packet> (<model>)
 3. <packet> (<model>) after 1

DECISIONS  (reply "all yes" or "3: B, rest yes")
 1. <question>
    A) <option>   B) <option>
    Recommend: A because <short>
 2. ...

ENVELOPE  (I will do these without asking; nothing else)
 - write to agent/* branches and merge into <dev branch>
 - deploy to <tier/URL> using <config>        <- only if you list it
 - run local D1 migrations
 NOT included: production deploys, remote D1 writes, DNS, secrets, new dependencies, anything the CLAUDE.md gates.
 Staged for your one-word yes at the end: <e.g. QA -> Prod promotion>

STOP CONDITIONS
 - checks fail twice on a packet
 - conflict with your edits in a shared file
 - budget of <N> worker runs exceeded

DELIVERY: review package with <branch/URL>, ETA <rough>, usage <rough>
```

Keep to one screen. Skip any section that is empty. Do not ask anything that the policy file already answers.
