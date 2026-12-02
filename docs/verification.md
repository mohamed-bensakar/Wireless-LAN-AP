# Verification Guide

These are the results the configuration is designed to produce. Run each check in Packet Tracer to confirm it.

## Laptop1 and Laptop2 (router Wi-Fi `Default`)

1. Click the laptop and open **Desktop > Command Prompt**.
2. Type `ipconfig`.
3. The address should be in `192.168.0.100` to `192.168.0.149`, with gateway `192.168.0.1`.
4. Type `ping 192.168.0.1`. It should succeed.

## Laptop0 (access point Wi-Fi `WIFI 1`)

1. Open **Desktop > PC Wireless** and check that it is connected to `WIFI 1`.
2. In **Command Prompt**, type `ipconfig`.
3. As the file is saved, the address should be `169.254.x.x`. Compare this with the [finding](../README.md#-finding-laptop0).
4. Try the fix in [planned improvements](improvements.md), then run `ipconfig /renew`.

## Between the two Wi-Fi networks

From Laptop1, ping the address Laptop0 shows. Note the result and compare it with the addresses above.
