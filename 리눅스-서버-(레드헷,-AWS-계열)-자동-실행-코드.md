#!/bin/bash
### BEGIN INIT INFO
# Provides:          httpd-autostart
# Required-Start:    $network
# Required-Stop:     $network
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Description:       Starts Apache HTTPD on boot
### END INIT INFO

case "$1" in
  start)
    echo "Starting httpd..."
    /usr/sbin/httpd -k start
    ;;
  stop)
    echo "Stopping httpd..."
    /usr/sbin/httpd -k stop
    ;;
  restart)
    echo "Restarting httpd..."
    /usr/sbin/httpd -k restart
    ;;
  *)
    echo "Usage: $0 {start|stop|restart}"
    exit 1
    ;;
esac
exit 0




