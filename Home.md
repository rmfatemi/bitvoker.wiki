Welcome to the **bitvoker** wiki!

Below are some creative usage scenarios:

1. **Daily Automated Rsync Backup Notification (Cron Job):**
    ```bash
    0 2 * * * rsync -avh /path/to/source /path/to/backup && echo "Backup complete at $(date)" | openssl s_client -connect <server-ip>:8084
    ```

2. **Aggregated System Health Check:**
    Combine multiple system metrics into one comprehensive update:
    ```bash
    */5 * * * * (echo "System Health at $(date):" && \
    echo "CPU: $(top -bn1 | grep 'Cpu(s)' | awk '{print $2 + $4 \"%\"}')" && \
    echo "Memory Usage:" && free -h && \
    echo "Disk Usage:" && df -h) | openssl s_client -connect <server-ip>:8084
    ```

3. **Log Monitoring Alert (Event-Driven):**
    Monitor a log file for errors and trigger notifications when issues occur:
    ```bash
    tail -F /var/log/application.log | grep --line-buffered "error" | while read -r line; do
      echo "Alert: $line (detected at $(date))" | openssl s_client -connect <server-ip>:8084
    done
    ```

4. **Docker Event Notification:**
    Pipe Docker events directly to **bitvoker**:
    ```bash
    docker events --filter 'event=start' --filter 'event=stop' | while read event; do
      echo "Docker Event: $event" | openssl s_client -connect <server-ip>:8084
    done
    ```

5. **Custom Aggregated Alert Script:**
    Create a custom script that aggregates several checks and sends a notification only if issues are detected. Save the following as `healthcheck.sh` and schedule it via cron:
    ```bash
    #!/bin/bash
    LAST_IP_FILE="/tmp/last_ip.txt"
    CURRENT_IP=$(curl -s https://api.ipify.org)
    LAST_IP=$(cat "$LAST_IP_FILE" 2>/dev/null)

    if [ "$CURRENT_IP" != "$LAST_IP" ]; then
        echo "External IP updated to: $CURRENT_IP at $(date)" | openssl s_client -connect <server-ip>:8084
        echo "$CURRENT_IP" > "$LAST_IP_FILE"
    fi
    ```
    And add to cron:
    ```bash
    */15 * * * * /path/to/healthcheck.sh
    ```

6. **Website Content Monitoring:**
 Monitor a webpage for specific content (e.g., a deal or release) and trigger an alert through **bitvoker**. For example, use this minimal Bash script:
    ```bash
    #!/bin/bash
    # /usr/local/bin/bitvoker-cron.sh
    # This script fetches Microcenter's Specials page, prepends an AI pre-prompt,
    # and sends it to Bitvoker.
    URL="https://www.microcenter.com/site/specials.aspx"
    SERVER_IP="your.server.ip"      # Replace with your Bitvoker server IP
    PORT="8083"                     # Use 8084 for TLS
    
    PREPROMPT="Summarize and extract any notable computer component deals from the text below:"
    PAGE_CONTENT=$(curl -s "$URL")
    MESSAGE="${PREPROMPT}\n\n${PAGE_CONTENT}"
    echo -e "$MESSAGE" | nc $SERVER_IP $PORT
    ```
Then make it executable `chmod +x /usr/local/bin/bitvoker-cron.sh` and add your cronjob `*/10 * * * * /usr/local/bin/bitvoker-cron.sh`

These examples illustrate just a portion of the creative ways you can integrate **bitvoker** into your environment. By chaining and piping various system commands, you can engineer powerful, automated notifications tailored to your specific homelab or production needs.
