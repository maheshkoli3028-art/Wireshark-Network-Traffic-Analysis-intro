# Wireshark-Network-Traffic-Analysis-intro
Hands-on Wireshark project covering network traffic analysis, packet capture, protocol inspection, custom columns, coloring rules, configuration profiles, HTTP analysis, and TCP stream inspection.
# Wireshark Network Traffic Analysis

**Installation | Capture Setup | Packet Inspection | HTTP Stream Analysis**

## 1. Project Overview

Wireshark is a network protocol analyzer used to capture and inspect packets moving through a network interface. It helps users understand communication between devices, troubleshoot network problems, and learn how protocols such as DNS, TCP, TLS, and HTTP work.

This project demonstrates the basic Wireshark workflow, including choosing an interface, customizing packet-list columns and colours, creating profiles, changing the layout, capturing HTTP traffic, and following a stream.

## 2. Objectives

- Install Wireshark and verify that packet capture works.
- Select the correct network interface for analysis.
- Add useful columns to the packet list.
- Understand packet colouring and create a custom profile.
- Change the interface layout to suit analysis.
- Capture and inspect HTTP packets in an authorized test environment.
- Follow a TCP stream to view client/server conversation.
- Understand the risks of plaintext traffic and how to protect it.

## 3. Tools and Requirements

- A computer running Windows, Linux, or macOS.
- Wireshark downloaded from the official website: https://www.wireshark.org/
- A network connection and permission to capture traffic on the selected device/network.
- A browser and a safe HTTP test page or a local test web server.
- Administrator/root permissions may be needed to capture packets, depending on the operating system.

## 4. Step 1 – Install and Set Up Wireshark

### Windows

1. Open https://www.wireshark.org/ and download the official Windows installer.
2. Run the installer and follow the setup wizard.
3. When prompted, install Npcap if offered; it enables packet capture on Windows.
4. Accept the installer's default options unless your environment requires otherwise.
5. Finish installation and launch Wireshark.
6. If capture permissions or a driver issue occurs, follow the official Wireshark/Npcap troubleshooting guidance for your operating system.

### Linux (Debian/Ubuntu/Kali example)

Run the following commands in a terminal:

```bash
sudo apt update
sudo apt install wireshark
```

### Screenshot – Wireshark Installation

<img width="923" height="520" alt="image" src="https://github.com/user-attachments/assets/1740c3a6-9c81-4a2d-99c0-304a3d0e5886" />

## 5. Step 2 – Choose the Network Interface to Analyse

On the Wireshark start screen, the available interfaces may include Wi-Fi, Ethernet, loopback, and virtual-machine adapters.

For this project, we can use the Wi-Fi network interface. The interface with a moving activity graph is often carrying traffic, but verify it rather than guessing.

1. Open Wireshark and look at the interface list.
2. Generate a small amount of normal traffic, such as opening your own test website, and watch which interface graph changes.
3. Double-click the appropriate interface to begin capturing, or select it and click the shark-fin Start button.
4. To stop, click the red square Stop button.

### Screenshot – Network Interface Selection

<img width="988" height="528" alt="image" src="https://github.com/user-attachments/assets/55d3d0a7-7e15-4948-b9b6-d6f5c0846ff4" />


## 6. Step 3 – Start, Stop, and Save a Capture

1. Start a capture on the selected interface.
2. Generate only the traffic needed for your test.
3. Stop the capture when enough packets have been collected.
4. Save it with File > Save As and use the `.pcapng` format.
5. Use a descriptive filename such as `wireshark-http-lab.pcapng`.

### Screenshot – Packet Capture

<img width="922" height="493" alt="image" src="https://github.com/user-attachments/assets/9c227111-5bdb-4c24-9a78-bcd7c90cfe82" />

## 7. Step 4 – Add Custom Columns

Columns make packet lists easier to understand. Useful fields include source/destination addresses, ports, protocol, length, and time.

1. Select a packet that contains the field you want to display.
2. In the Packet Details pane, expand the relevant protocol field.
3. Right-click the field and choose Apply as Column (wording may vary by version).
4. Repeat for fields such as TCP source port, TCP destination port, or HTTP host, where available.
5. To edit columns manually, right-click a column header and choose Column Preferences, or open Preferences > Appearance > Columns.
6. Use the column settings to change the title, field type, and position.

### Screenshot – Custom Columns

<img width="922" height="491" alt="image" src="https://github.com/user-attachments/assets/a338daf0-e044-4855-a620-4f3746c59857" />
<img width="922" height="491" alt="image" src="https://github.com/user-attachments/assets/413195c5-145e-4ad9-b51e-c6ed44744a98" />

## 8. Step 5 – Packet Colouring

Wireshark colouring rules apply background/text colours to packets that match particular conditions. Colours help distinguish protocol types or identify unusual traffic; they are visual hints, not proof that a packet is malicious.

1. Open View > Coloring Rules to inspect the available rules.
2. Enable or disable rules as appropriate for the analysis.
3. Use the add/edit controls to create a rule with a display-filter expression, a rule name, and foreground/background colours.
4. Example display filters to explore:

```text
dns
tcp
icmp
http
```

5. Use the filter bar to validate an expression before adding it to a rule.
6. Restore the default rules if the display becomes confusing.

### Screenshot – Packet Colouring

<img width="922" height="491" alt="image" src="https://github.com/user-attachments/assets/618e3ffa-2b48-4c2a-945e-c244663eec13" />
<img width="922" height="492" alt="image" src="https://github.com/user-attachments/assets/86d74487-1c16-4eb8-93a0-d47cc84932f0" />
<img width="978" height="522" alt="image" src="https://github.com/user-attachments/assets/93082be5-c2cd-42aa-b904-dff3c9a1a52d" />
<img width="978" height="523" alt="image" src="https://github.com/user-attachments/assets/72a9b1a2-a242-4f7a-b141-aac385e5da77" />


## 9. Step 6 – Create and Use Profiles

Profiles store interface preferences such as columns, colouring rules, display filters, and layout choices. They are useful for keeping separate configurations for different labs.

1. Open Edit > Configuration Profiles (in some versions, the menu may be named Configuration Profiles).
2. Create a new profile and give it a clear name, for example `HTTP Lab`.
3. Select the new profile and apply it.
4. Configure your preferred columns, colouring rules, and layout while that profile is active.
5. Switch back to the default profile when you want the original configuration.

### Screenshot – Configuration Profile

<img width="922" height="493" alt="image" src="https://github.com/user-attachments/assets/48740563-9029-441d-9215-ed8856130652" />
<img width="922" height="492" alt="image" src="https://github.com/user-attachments/assets/afba2270-e026-4bfc-ba7f-ddde2a7f075f" />


## 10. Step 7 – Change the Wireshark Layout

Wireshark commonly shows three main panes:

- Packet List
- Packet Details
- Packet Bytes

The exact layout options depend on the version.

1. Open Edit > Preferences and find the Appearance or Layout section.
2. Choose a layout that places the packet list, packet details, and packet bytes where you prefer.
3. Apply the change and select a packet to verify that the panes are readable.
4. For beginner analysis, keep the packet list at the top and packet details/bytes below or beside it.

### Screenshot – Wireshark Layout

<img width="922" height="493" alt="image" src="https://github.com/user-attachments/assets/f27a1e2b-ecaa-4422-adae-88ef0bb792b1" />
<img width="922" height="493" alt="image" src="https://github.com/user-attachments/assets/09312c1c-be8d-4887-88b8-c0ede28a1994" />


## 11. Step 8 – Capture and Inspect HTTP Packets

HTTP is an application-layer protocol. Traditional HTTP does not encrypt its contents, while HTTPS protects application data using TLS.

Modern websites usually redirect to or use HTTPS, so an ordinary browser visit may not produce readable HTTP content.

1. Use a local test web server or an HTTP test page that you own or are authorized to use. Avoid logging into accounts or sending private information during this exercise.
2. Start capturing on the interface carrying the test traffic.
3. Generate a request to the HTTP test page.
4. In the display-filter bar, enter `http` and press Enter.
5. If no packets appear, the traffic may be HTTPS, the wrong interface may be selected, or the capture may have started too late.
6. Select an HTTP packet and inspect the Packet Details pane for request method, host, URI, response status, and headers when those fields are present.
7. Stop the capture and save the lab file if needed.

### Useful Display Filters

```text
http
http.request
http.response
tcp.port == 80
```

**Note:** Display filters only change which captured packets are shown; they do not limit what was captured. Capture filters, set before capture, are a different feature.

### Screenshot – HTTP Packet Inspection

<img width="923" height="491" alt="image" src="https://github.com/user-attachments/assets/836023b2-db02-4a1f-b63c-5738d57f3dc0" />


### Screenshot – HTTP Request Details

<img width="923" height="491" alt="image" src="https://github.com/user-attachments/assets/9dbd1ddc-4ea8-4b3b-b4e3-d7616b0ae229" />


## 12. Step 9 – View Client and Server Using Follow Stream

Follow Stream reconstructs the application conversation carried by a selected transport stream. For TCP, it can display data exchanged in both directions, where the protocol and capture provide readable content.

1. Select a packet belonging to the conversation, such as a TCP or HTTP packet.
2. Right-click it and choose Follow > TCP Stream. For suitable traffic, other stream types may be available.
3. Review the conversation window. Wireshark uses different colours to distinguish the two directions; the window identifies client/server direction according to the selected stream.
4. Use the stream selector to move between streams if needed.
5. Close the stream window when finished. Wireshark may apply a stream filter to the packet list.
6. Remember that encrypted TLS/HTTPS payloads will not normally appear as readable webpage content without appropriate, authorized decryption setup.

### Screenshot – Follow TCP Stream

<img width="923" height="493" alt="image" src="https://github.com/user-attachments/assets/335cc3b3-ebe6-4557-b751-9bf02ed62ad2" />


### Screenshot – Client and Server Communication

<img width="923" height="494" alt="image" src="https://github.com/user-attachments/assets/267ec933-612c-429e-9a1d-b7532509e88b" />


## 13. Security Observations

During this practical exercise, the following security concepts can be understood:

- Wireshark helps monitor and inspect network communication.
- HTTP traffic can expose readable application data because it is not encrypted.
- HTTPS uses TLS to protect application data during transmission.
- TCP streams help analysts understand communication between clients and servers.
- Display filters make it easier to investigate specific protocols and packets.
- Packet capture should only be performed on networks and devices where permission is granted.

## 14. Conclusion

This project introduces the main Wireshark workflow: installation, interface selection, packet capture, custom columns, colouring rules, profiles, layout configuration, HTTP inspection, and following a stream to understand client/server communication.

The controlled plaintext demonstration shows why encryption is important. The final report should include screenshots from the actual lab and observations recorded during the exercise.

## 15. References

1. Wireshark Official Website: https://www.wireshark.org/
2. Wireshark User's Guide: https://www.wireshark.org/docs/wsug_html_chunked/
3. Wireshark Display Filter Reference: https://www.wireshark.org/docs/dfref/
4. Npcap Official Website: https://npcap.com/

---

**Project:** Wireshark Network Traffic Analysis  
**Category:** Cybersecurity | Network Security  
**Tool:** Wireshark  
**Environment:** Windows / Linux / Kali Linux  
**Purpose:** Educational and authorized network traffic analysis
