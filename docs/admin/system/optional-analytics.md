# Optional analytics

To help the Open Paging Server Project improve, you opt-in to share basic analytics. When enabled, a daily report is sent every day at 05:00. Tracebacks of crashes without personally identifiable information will also be sent to the project as well. `analyticsd.py` handles analytics and is loaded only if analytics is enabled. No data is sent to the Open Paging Server Project when disabled but the analytics server is used for certain tasks (such as IP readback).

## Information sent to the Open Paging Server Project

- IP address (received by server as a byproduct)
- Operating system or distribution name and kernel release
- Host manufacturer and model, or machine architecture
- CPU model
- Total RAM in bytes
- Total and used disk space in bytes
- Open Paging Server version
- System uptime in seconds
- Installed package count
- Network classification (`private`, `public`, or `mixed`) and counts of private and public IP addresses
  
## Purpose & use of data collected

Data collected is used for the following purposes:

- Development of Open Paging Server (fixing bugs, new features)
- General improvement of the Open Paging Server Project
- Hardware research (which hardware Open Paging Server is used on)
- General public stats (For example, the server count on the openpagingserver.org homepage)
- During contact or support with a staff member (you can share your analytics ID so a staff member can pull information about your system)
  
## Privacy Policy

By opting-in to analytics, you agree to our [Privacy Policy](https://www.openpagingserver.org/privacypolicy/analytics/).


