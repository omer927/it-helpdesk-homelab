# Lab 01: Ubuntu Linux High CPU Triage & Process Termination

## Ticket Summary 
* **System:** Ubuntu Linux VM (UTM on MACOS)
* **Issue Reported:** John's Workstation is experiencing severe lag and high CPU utilization as is the only one experiencing this issue.
* **Status:** Resolved (Logged in Jira Service Management)

## Troubleshooting Steps (CompTIA 6-step Methodology)
1. **Identify the Problem & Establish a Theory:** Checked live system resources usage to determine if a runaway process was absorbing to much of the CPU.
2. **Test the Theory:** Run `top` in the terminal and observed a background `yes` process (`yes > /dev/null &`) consuming ~100% of CPU resources.
3. **Establish Action Plan & Implement Fix:** Quit `top` (`q`) and terminated the runaway process using `kill <PID>`.
4. **Verify System Functionality:** Re-checked `top` to confirm CPU utilization dropped back to normal idle levels and system responsiveness was restored.
5. **Document Findings:** Logged root cause and resolution steps in Jira for Tier 1 refernce.

## Key Takeways
* Applied the CompTIA A+ learned Troubleshooting methodology by checking simple resources bottlenecks first rather than rebooting the machine
* Learned how to monitor live CPU/memory metrics (`top`) and safely terminate unresponsive process (`kill <PID>`) in Linux.
