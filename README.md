# Rotate Certificates on Talos Linux
get all certs
```
talosctl --talosconfig talosconfig -n <IP_CONTROL_PLANE> get secrets -o yaml
```

rotate ca talos
```
talosctl --talosconfig talosconfig -n <CONTROLPLANE> rotate-ca --dry-run=true --talos=true --kubernetes=false
talosctl --talosconfig talosconfig -n <CONTROLPLANE> rotate-ca --dry-run=false --talos=true --kubernetes=false
```

rotate ca kube
```
talosctl --talosconfig talosconfig -n <CONTROLPLANE> rotate-ca --dry-run=true --talos=false --kubernetes=true
talosctl --talosconfig talosconfig -n <CONTROLPLANE> rotate-ca --dry-run=false --talos=false --kubernetes=true
```

rotate certs
```
talosctl --talosconfig talosconfig -n <CONTROLPLANE> rotate-certs --dry-run=true --talos=false --kubernetes=true
talosctl --talosconfig talosconfig -n <CONTROLPLANE> rotate-ca --dry-run=false --talos=false --kubernetes=true
```

get machineconfig
```
talosctl get machineconfig -n <NODE_IP> -o jsonpath='{.spec}' > machineconfig.yaml
```
