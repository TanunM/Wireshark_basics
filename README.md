# WireShark_Basics

## Introduction
Wireshark is one of the most widely used network protocol analyzers. It allows you to capture, filter, and analyze network traffic in real-time or from saved capture files. Whether used for troubleshooting, security monitoring, or learning about network protocols, Wireshark provides detailed visibility into packet-level communication on a network.

## Objective
The goal of this Lab is to introduce the basics of using Wireshark for packet capturing and analysis. By following the steps, you can learn how to:
* Install and set up Wireshark
* Configure profiles and capture options
* Capture and analyze traffic using both the GUI and command line (dumpcap)
* Apply filters to focus on specific traffic
* Configure name resolution
* Use timestamps to analyze latency and anomalies
* Extract files from capture data
* Interpret high-level statistics for troubleshooting

## Requirements and Tools
* A machine running Linux, Windows, or macOS
* Wireshark application.

## Install Wireshark
* Depending on the OS, download Wireshark from its [official website](https://www.wireshark.org/download.html).  
* For most Linux distributions, it may come pre-installed. Check by:
```bash
where wireshark
```
* If Wireshark is not installed, install it using the distribution’s package manager:
```bash
	sudo apt install wireshark
```
* Launch WireShark
```bash
sudo wireshark
```

## Profile Setup
1. On the bottom right corner, right-click on the profile and set a new profile. Input a name and save it.
2. Adjust zoom using the +/- icons on the top right corner.
3. To adjust column gaps, click on the column icon beside the zoom.
4. To change preferences, go to **Edit → Preferences**.

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/1.%20preferences.png'/>

5. You can change layout on the **layout** section.

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/2.%20layout.png'/>

6. In the **Column section**, you can add or remove columns. For example, add **Delta time displayed** next to the time column (this shows the time between packets).

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/3.%20colomn_setup.png'/>

7. You can also right-click on a detail in packet details and set it as a column.
8. To change the time display format, use the **View tab**.
9. To colorize different packet types, go to **View → Coloring Rules**. Add rules with a name, filter, and background color.

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/4.%20coloring_rules.png'/>

10. For quick access to filters, add filter buttons. Enter the filter in the search bar, click the plus button on the right side, give it a name, and save. A button will appear on the far right of the search bar.  

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/6.%20adding_filter_button.png'/>

## Network Capture
1. From the home page, select the local interface you want to capture from.
2. Click the **settings icon** and then **Manage Interfaces** to choose which interfaces to display.
3. You can set **snaplength** to limit the amount of data captured per packet (useful for efficiency).
4. Always save capture files for later analysis. In the **Output section**, set a location, file size, and auto-save options.
5. Example: setting the file size to **500 MB** will create new files automatically once the limit is reached.
6. Using a **ring buffer** of 5–10 files ensures Wireshark overwrites old files when the buffer limit is reached, preventing disk exhaustion.  

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/7.%20save_file.png'/>

## Capturing Packets using Command Line
1. dumpcap is the packet capture engine wireshark is built on and we can use it to capture packets using the command line.
2. By using the below command we can see all the interfaces on the system
```bash
dumpcap -D
```
3. Capture on a specific interface:
```bash
dumpcap -i [number]
```
4. Save capture to a file:
```bash
dumpcap -i 1 -w /tmp/wireshark_capture/sample.pcapng
```

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/8.%20dumpcap_1.png'/>

5. Use ring buffer to control file size and number of files:
```bash
dumpcap -i 1 -w /tmp/wireshark_capture/sample.pcapng -b filesize:500000 -b files:10
```

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/9.%20dumpcap_2.png'/>

6. See available options:
```bash
dumpcap --h
```

## Filter Traffic
1. Filters allow you to focus on relevant traffic
2. Alternatively, right-click on a packet, hover over **Filter Conversation**, and select the desired filter.

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/10.%20filter_1.png'/>

3. You can also add more conditions using the **and** operator.
4. Another option is to right-click on the details, hover over **Prepare as Filter**, and select an option to add the condition along with the previous one.  

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/11.%20filter_2.png'/>

5. If you want to exclude certain traffic, you can use the **not** operator:  
```
not (arp or ipv6)
``` 
6. You can also specify multiple ports using the in parameter:
```
tcp.port in {80 443 8080}
```

## Name Resolution
1. In order to reconfigure name resolution, go to **Preferences** and on the left side select **Name Resolution**.
2. If you check **Resolve transport names**, it will add names to the known ports.

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/12.%20mac.png'/>

3. To resolve the actual names of IP addresses, check **Resolve network (IP) addresses**.

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/13.%20name_resolution.png'/>

4. After selecting these, the next checkboxes are crucial for deciding how the application will resolve the names.
5. For example, you may enable:
     * Use capture DNS packet data for name resolution
     * Use your system’s DNS settings for name resolution
6. If you go to **Statistics** on the top bar, you will see a list of host DNS setting names.

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/14.%20host_dns.png'/>

7. Another way to set name resolution is through the **View** bar by selecting **Reload as File Format/Capture**. In the packet details, you will see a **Name Resolution BLOCK**, where you can check the record and find associated DNS names. These can be saved for sharing or future use.

<img src='http://github.com/TanunM/Wireshark_basics/blob/main/gallery/15.%20name_block.png'/>

8. You can also remove previously saved names if needed.  

## Using Time Column
The Time column is important because it indicates when each packet hits the interface. This is essential for locating activity at specific times.  
1. You can set a **time reference** for a specific packet, which works like a stopwatch.

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/16.%20time_ref.png'/>

2. To reset all time references, go to **Edit → Reset**.

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/17.%20reset_time_ref.png'/>

3. For multi-threaded packets, you can set **time since previous frame** from **Packet Details → Timestamps → Time since previous frame**.  
This helps to identify the time gap between frames and is useful for detecting delays or anomalies.

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/18.%20time_start_frame.png'/>

## Reading PCAPs Statistics
There are thousands of protocols running simultaneously, making it impractical to check each packet manually. Instead, **Statistics** provides a high-level overview to help filter potential issues.  
1. Go to **Statistics → Conversations** to open a new window with multiple options.
2. Example: You may observe 260 conversations on IPv4. Looking at ports, you might notice that an IP such as `2.15` is scanning ports randomly from 1 to 999, which is cause for concern.

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/19.%20port.png'/>

3. To focus on a specific interaction, right-click on a conversation and select **Apply as Filter → Selected → A<->B**.
4. This allows you to view only the conversation between those two endpoints.  

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/20.%20filter.png'/>

## Extract Files from PCAPs
In cybersecurity, CTFs, or general learning, it is often useful to extract files from packet captures using Wireshark’s built-in functionality.  
1. First, enable **Allow subdissector to reassemble TCP** from protocol preferences by right-clicking the protocol in the packet details.  

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/21.%20reassemble_tcp.png'/>

2. By default, Wireshark can extract up to 5 types of objects.  

<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/22.%20export_obj.png'/>

3. Example: Extracting an HTTP file — Wireshark can successfully extract and save it locally.
4. Wireshark can also extract executable files, binaries, and more.
5. You can also search for a **data stream** to better understand the type of data contained within an executable or other file type.  


<img src='https://github.com/TanunM/Wireshark_basics/blob/main/gallery/24.%20stream.png'/>


* Exercise caution. If malware is present in the capture, extracting is safe, but executing the file could infect your machine.  

## Troubleshooting
* No traffic captured: Ensure the correct interface is selected and that traffic is actually flowing.
* Permission denied: Run Wireshark or Dumpcap with elevated privileges (sudo on Linux).
* Capture file too large: Use ring buffer options or set a smaller file size limit.
* Name resolution not working: Verify DNS settings or enable “Use capture DNS packet data.”

## Key Learning
* Profiles, filters, and coloring rules enhance usability and make captures easier to interpret.
* dumpcap provides a lightweight command-line way to capture traffic.
* Filtering captured traffic is essential for narrowing analysis to relevant data.
* Time columns and statistics help identify anomalies such as delays, port scans, or suspicious behavior.
* Extracting files from captures is useful but must be done cautiously, especially with executables.
* Saving captures efficiently ensures practical and safe analysis.

## Reference
1. [WireShark_Documentation](https://www.wireshark.org/docs/)
2. [Learn Wireshark part-1](https://www.youtube.com/watch?v=OU-A2EmVrKQ)
3. [Learn Wireshark part-2](https://www.youtube.com/watch?v=nWvscuxqais)
4. [Learn Wireshark part-3](https://www.youtube.com/watch?v=DAtyzE1TUlI)
5. [Learn Wireshark part-4](https://www.youtube.com/watch?v=Atde35_9AAc)
6. [Learn Wireshark part-5](https://www.youtube.com/watch?v=-HDpYR_QSFw)
7. [Learn Wireshark part-6](https://www.youtube.com/watch?v=gfxxCBCKvMU)
8. [Learn Wireshark part-7](https://www.youtube.com/watch?v=SllJu5MdkAg)
9. [Learn Wireshark part-8](https://www.youtube.com/watch?v=ZNS115MPsO0)
10. [Learn Wireshark part-9](https://www.youtube.com/watch?v=Fn__yRYW6Wo)
