# Printer Management and CUPS

## 1. Printer Basics

A printer is a device that produces physical output from digital documents.

Linux uses a printing system to communicate with physical printers.

- **Physical Printer:** The actual hardware device.
- **Logical Printer:** A software-defined printer configuration that represents a physical printer or a printing destination.

### Printer Types

- **Local Printer:** Connected directly to the computer, usually through USB.
- **Network Printer:** Connected through a network and available to multiple computers.

## 2. What Is CUPS?

**CUPS (Common UNIX Printing System)** is a printing system used on Linux and other Unix-like operating systems.

CUPS manages:
- Printers and printer configuration.
- Print queues and print jobs.
- Local and network printers.
- Printer sharing and access control.

CUPS commonly uses IPP (Internet Printing Protocol).

### Important Components

| Component | Purpose |
|---|---|
| `cupsd` | CUPS background service |
| `cupsctl` | Manage CUPS server settings |
| `lp` | Submit print jobs |
| `lpq` | Display print queue |
| `lpr` | Submit a file to a printer |
| `lpadmin` | Configure printers |
| `lpstat` | Display printer and job status |

## 3. CUPS Configuration

### Web Interface

Open this address in a browser:

```text
http://localhost:631
```

The web interface allows administrators to:
- Add and remove printers.
- Manage print jobs.
- Configure printer options.
- View printer status.

### Important Configuration Files

| File | Purpose |
|---|---|
| `/etc/cups/cupsd.conf` | CUPS server settings and access control |
| `/etc/cups/printers.conf` | Printer definitions |
| `/etc/cups/ppd/` | Legacy PPD printer descriptions, when used |
| `/var/spool/cups/` | Print queue and spool data |

**Important:** Do not normally edit `printers.conf` directly. Use the CUPS web interface or `lpadmin`.

After changing CUPS configuration:

```bash
sudo cupsd -t
sudo systemctl reload cups
```

## 4. Installing and Starting CUPS

### Debian / Ubuntu

Install CUPS:

```bash
sudo apt update
sudo apt install cups
```

Start and enable the service:

```bash
sudo systemctl enable --now cups
```

Check service status:

```bash
systemctl status cups
```

Check the version:

```bash
cups-config --version
```

On many distributions, the service is named `cups`.

## 5. Basic Printer Configuration

### Using the Web Interface

1. Open `http://localhost:631`.
2. Select **Administration**.
3. Choose **Add Printer**.
4. Select a detected local or network printer.
5. Configure its name and options.
6. Complete the setup.

The available options depend on the printer and installed drivers.

### Using the Command Line

List configured printers:

```bash
lpstat -p -d
```

List available printer devices:

```bash
lpinfo -v
```

Add a printer (example using an IPP network printer):

```bash
sudo lpadmin -p OfficePrinter \
  -E \
  -v ipp://192.168.1.50/ipp/print \
  -m everywhere
```

Options:

- `-p`: Printer name.
- `-E`: Enable the printer and allow connections during configuration.
- `-v`: Printer device URI.
- `-m`: Printer driver or model.

The example address is only a placeholder. Use the actual device URI supported by your printer.

Set the default printer:

```bash
sudo lpadmin -d OfficePrinter
```

Remove a printer:

```bash
sudo lpadmin -x OfficePrinter
```

## 6. Print Queues and Print Jobs

A **Print Queue** stores print jobs waiting to be processed.

A **Print Job** is a document or file submitted for printing.

The CUPS spool directory is:

```text
/var/spool/cups/
```

Do not manually delete files from this directory. Manage jobs using CUPS commands.

### Submit a Print Job

Print a file using the default printer:

```bash
lp file.txt
```

Print using a specific printer:

```bash
lp -d OfficePrinter file.txt
```

Using the traditional `lpr` command:

```bash
lpr file.txt
lpr -POfficePrinter file.txt
```

Print multiple copies:

```bash
lp -n 3 file.txt
```

Set a job title:

```bash
lp -t "Test Document" file.txt
```

### View Print Jobs

```bash
lpq
lpq -a
lpq -POfficePrinter
```

Modern CUPS status commands:

```bash
lpstat -o
lpstat -o OfficePrinter
lpstat -p
lpstat -t
lpstat -d
```

### Remove Print Jobs

Remove a specific job:

```bash
cancel JOB_ID
```

Remove all jobs from a printer:

```bash
cancel -a OfficePrinter
```

Traditional commands:

```bash
lprm JOB_ID
lprm -
lprm -POfficePrinter -
```

`lprm -` removes all jobs belonging to the current user, subject to permissions.

## 7. Printer Queue Management

CUPS provides commands to control whether a printer accepts jobs and whether it can process them.

### Accept or Reject New Jobs

Accept new jobs:

```bash
sudo cupsaccept OfficePrinter
```

Reject new jobs:

```bash
sudo cupsreject OfficePrinter
```

- `cupsaccept`: Allows new jobs to enter the queue.
- `cupsreject`: Rejects new jobs. Existing queued jobs are not automatically deleted.

### Enable or Disable Printing

Enable printing:

```bash
sudo cupsenable OfficePrinter
```

Disable printing:

```bash
sudo cupsdisable OfficePrinter
```

- `cupsenable`: Allows the printer to process jobs.
- `cupsdisable`: Stops the printer from processing jobs. Existing jobs may remain queued.

**Important difference:**

| Command | Function |
|---|---|
| `cupsaccept` | Accept new jobs |
| `cupsreject` | Reject new jobs |
| `cupsenable` | Allow printing |
| `cupsdisable` | Stop printing |

### Check Printer Status

```bash
lpc status all
lpc status OfficePrinter
```

`lpc` is a traditional printer-control command. Its availability and supported features depend on the installed compatibility tools.

Modern alternatives:

```bash
lpstat -p
lpstat -t
```

## 8. Move Print Jobs

Move one job to another printer:

```bash
sudo lpmove JOB_ID OfficePrinter
```

Move all jobs from one printer to another:

```bash
sudo lpmove OldPrinter NewPrinter
```

Check the queues after moving jobs:

```bash
lpq -a
lpstat -o
```

## 9. Network Printing and Sharing

CUPS can manage network printers and share local printers with other systems.

Common protocols:

| Protocol | Purpose |
|---|---|
| IPP | Modern network printing protocol |
| IPPS | IPP over TLS |
| LPD/LPR | Traditional network printing protocol |
| AppSocket / JetDirect | Commonly uses TCP port 9100 |

Common ports:

- TCP 631: IPP.
- TCP 515: LPD/LPR.
- TCP 9100: AppSocket / JetDirect.

### Basic CUPS Server Settings

Main configuration file:

```text
/etc/cups/cupsd.conf
```

CUPS normally listens on the local interface. To allow network access, an administrator must configure listening addresses, access rules, and firewall settings appropriately.

Example setting:

```text
Port 631
```

For printer sharing, CUPS also provides:

```bash
sudo cupsctl --share-printers
```

To disable printer sharing:

```bash
sudo cupsctl --no-share-printers
```

**Security:** Do not expose the CUPS administration interface to untrusted networks. Use appropriate access controls and firewall rules.

## 10. Troubleshooting

Check whether CUPS is running:

```bash
systemctl status cups
```

Check printer status:

```bash
lpstat -t
```

Check available devices:

```bash
lpinfo -v
```

Check CUPS configuration:

```bash
sudo cupsd -t
```

View service logs:

```bash
sudo journalctl -u cups
```

On systems that use a CUPS error log:

```bash
sudo tail -f /var/log/cups/error_log
```

Restart CUPS:

```bash
sudo systemctl restart cups
```

Common problems:

- CUPS service is stopped.
- Printer is disconnected or unavailable.
- Incorrect printer URI.
- Missing or incompatible printer driver.
- Print queue is paused or disabled.
- User does not have permission to print.
- Network connectivity or firewall problems.
- Printer is out of paper or reports a hardware error.

## Important Notes

- CUPS stands for Common UNIX Printing System.
- `cupsd` is the CUPS background service.
- `cupsd.conf` stores server configuration.
- `printers.conf` stores printer definitions.
- `lp` and `lpr` submit print jobs.
- `lpq` and `lpstat` display queue information.
- `cancel` and `lprm` remove print jobs.
- `cupsaccept` and `cupsreject` control new job submissions.
- `cupsenable` and `cupsdisable` control printer processing.
- `lpadmin` manages printer configuration.
- IPP commonly uses TCP port 631.
- Use CUPS commands instead of manually modifying spool files.
