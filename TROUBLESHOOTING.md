# Wazuh Startup Timeout Troubleshooting

## Environment

- Deployment: Wazuh OVA in VirtualBox
- CPU: 2 vCPU
- Memory: Approximately 4 GB RAM

## Problem

During startup, the Wazuh indexer and manager encountered systemd startup timeouts.

Both services were marked as failed because they did not complete startup within the configured timeout.

## Resolution

I increased the systemd startup timeout for both services.

This provided additional time for the services to complete initialization.

## Verification

After applying the change:

- The indexer started successfully.
- The manager started successfully.
- Both services remained functional after a system reboot.

## Lesson Learned

When troubleshooting service startup problems, distinguish between an actual service failure and a systemd startup timeout.

A service may require additional initialization time in a resource-constrained virtual machine.
