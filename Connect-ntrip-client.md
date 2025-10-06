### supervisor

/etc/default/gnss_stack

sudo vim /usr/local/bin/gnss_stack_supervisor.py 

sudo chmod +x /usr/local/bin/gnss_stack_supervisor.py

sudo systemctl daemon-reload

sudo systemctl restart gnss_stack.service

journalctl -u gnss_stack.service -f


