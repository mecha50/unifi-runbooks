# Allow only UptimeRobot to reach a monitored service (UCG-Fiber)

Based on Network 11.0.x. Menu names may differ between versions.

1. Note the internal IP and port of the monitored service.
2. Get the current IP list: https://cdn.uptimerobot.com/api/IPv4.txt
3. Create a **Network List** (not Object Manager) containing those IPs.
4. If the port forward can restrict by source, limit it to that list.
5. In the **Policy Table**, add an Allow policy from the list to the service,
   with a Block policy for all other sources below it.
6. Test from UptimeRobot, then confirm another external connection is refused.

The IP list changes over time and UniFi does not subscribe to the URL, so review it periodically.
