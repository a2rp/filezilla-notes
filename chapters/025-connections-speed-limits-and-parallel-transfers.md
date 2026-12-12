# Chapter 025: Connections, Speed Limits, and Parallel Transfers

## More connections are not always faster

A client may transfer multiple files concurrently or allow more than one connection. Raising the limit can improve throughput when the server and network support it, but too many connections can overload a small server, trigger rate limits, or cause account lockouts. A speed limit can help share a connection or avoid saturating a network.

Start with conservative defaults. Change one setting at a time, test with a small batch, and compare results. Follow the service owner’s limits. Do not use parallel connections to evade a server’s rate controls.

Example: uploading hundreds of tiny icons may benefit from a modest number of concurrent transfers, while a single large archive may be limited by network bandwidth. If the server reports too many connections, reduce concurrency and ask the admin for the permitted limit.

## Measure, do not guess

Record file count, total size, elapsed time, and error count. A faster transfer that creates missing files or repeated failures is not a successful optimization. Consider both network speed and server disk performance.

## Exercises with answers

1. **Will doubling parallel transfers always double speed?**  
   **Answer:** No. Bandwidth, server capacity, per-account limits, and file sizes affect results.

2. **The server rejects too many sessions. What should you do?**  
   **Answer:** Lower the connection limit and follow the administrator’s policy.

3. **What is a speed limit useful for?**  
   **Answer:** Sharing bandwidth or preventing the transfer from consuming all available network capacity.

## Challenge: tune a slow batch

A batch of small files is slow, but the server allows only four simultaneous sessions. How do you test performance safely?

**Solution:** Use no more than the authorized four connections, measure a small representative batch at a conservative setting, then change one concurrency or speed-limit setting at a time. Record duration and errors; keep the best reliable configuration without exceeding server limits.

## References

- [FileZilla Site Manager transfer settings](https://wiki.filezilla-project.org/Site_Manager)
