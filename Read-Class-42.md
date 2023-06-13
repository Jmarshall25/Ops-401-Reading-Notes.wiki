# Mimikatz

1. Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.

* Pass-the-hash: Attackers use Mimikatz to pass an exact hash string to log in to the target computer. 
* Pass-the-ticket: Mimikatz provides functionality for a user to pass a Kerberos ticket to another computer and log in with that user's ticket.
* Overpass-the-hash
* Kerberoast golden tickets
*  Kerberoast silver tickets
* Pass-the-cache

2. What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.

* Restrict admin privileges: limiting privileges to only users who need them.
* Disable password-caching: Mimikatz can gain access to cached passwords if this is not disabled. 
* Turn off debug privileges 
* Configure additional LSA protection

[Mimikatz](https://www.varonis.com/blog/what-is-mimikatz)
