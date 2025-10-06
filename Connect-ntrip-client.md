### supervisor

/etc/default/gnss_stack

sudo tee /usr/local/bin/gnss_stack_supervisor.py >/dev/null <<'PY'
# (вставь код отсюда)
PY
sudo chmod +x /usr/local/bin/gnss_stack_supervisor.py
sudo systemctl daemon-reload
sudo systemctl restart gnss_stack.service
journalctl -u gnss_stack.service -f


