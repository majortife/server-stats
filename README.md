# Server Stats

A Bash script that inspects and reports core Linux server performance and security metrics. Built following the [roadmap.sh Server Stats specification](https://roadmap.sh/projects/server-stats).

## Metrics Collected
- **System Info:** OS version and system uptime
- **Users:** Unique logged-in users and active session count
- **Resources:** Total CPU usage (%), memory usage (used/free percentages), and root partition disk usage (used/free)
- **Processes:** Top 5 processes by CPU usage and top 5 processes by memory usage
- **Security:** Last 5 failed login attempts (requires `sudo`)

## Installation & Usage

```bash
git clone [https://github.com/majortife/server-stats.git](https://github.com/majortife/server-stats.git)
cd server-stats
chmod +x server-stats.sh
```

Run without `sudo` (skips failed login log inspection):
```bash
./server-stats.sh
```

Run with `sudo` for full output including failed login attempts:
```bash
sudo ./server-stats.sh
```
