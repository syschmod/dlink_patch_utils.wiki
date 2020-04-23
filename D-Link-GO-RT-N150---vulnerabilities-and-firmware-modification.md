# D-link The Easy Router

### Disclaimers:
According to D-Link End-of-Life Policy (https://www.dlink.com/en/eol-policy)
the described device will not receive any bug fixes and security patches from
vendor. Because of that I didn't try to report below described vulnerabilities
to D-Link before publishing.

The following text is only a result of my exercise and a project for my studies
course. I do not guarantee that any of provided patches, tools or code works
or are secure.

I hereby inform that any D-Link's firmware contents shown below may be covered
with their copyright. It is obtained from their support servers and used here
in virtue of quotation right.

### Conventions used in this text
HTTP queries will be written as curl commands - cURL is well known tool,
which among others support HTTP

## Easy setup feature
One day few years ago I've got a D-Link GO-RT-N150 rev B1 wireless router
(https://eu.dlink.com/uk/en/products/go-rt-n150-wireless-n-150-easy-router?revision=deu_revb).
While viewing how the web configuration works, I've noticed some strange request
from the browser. The following POST query occurred before even logging in:
```
curl 'http://192.168.0.1/easysetup_cmds.php'  --data 'act=adminpsw'
```
And the response was:
```
<?xml version="1.0"?>
<adminpsw>
	<message>secretpassword</message>
</adminpsw>
```
Now we know, that accessing admin account is really easy thanks to the easy setup feature.

This device has only 2MB flash and 8MB RAM, so unfortunately there is no OpenWrt
or other Open Source firmware for it. That's how I began to deliberate how
to repair the firmware in this router.

## Reversing ```config.bin```
Few years later I've found this unused router again. Relying on an assumption
that there is possibility to disable the Easy Setup feature, I've considered
the ```config.bin``` file exported from router. ```binwalk``` indicated that
the file consists of SEAMA header and gzipped data. The gzipped data turned out
to be simply xml, which we will see a lot in the following sections.

To rebuild the configuration file, it is needed to understand the SEAMA header
structure. Based on my analysis and signature files from ```binwalk```
the structure of SEAMA is (numbers are big-endian here):

<table>
  <tr>
    <th>Offset</th>
    <th>0</th><th>1</th><th>2</th><th>3</th><th>4</th><th>5</th><th>6</th><th>7</th><th>8</th><th>9</th><th>a</th><th>b</th><th>c</th><th>d</th><th>e</th><th>f</th>
  </tr>
  <tr>
    <td>0x0000</td>
    <td colspan="4">SEAMA magic (5ea3a417)</td>
    <td colspan="4">Meta size</td>
    <td colspan="4">Data size</td>
    <td colspan="4">Data md5 checksum [0:4]</td>
  </tr>
  <tr>
    <td>0x0010</td>
    <td colspan="12">Data md5 checksum [4:16]</td>
    <td colspan="4">Meta ...</td>
  </tr>
  <tr>
    <td>...</td>
    <td colspan="16" rowspan="2">... Meta  (variable length, null seperated key=value pairs) ...</td>
  </tr>
  <tr>
    <td>...</td>
  </tr>
  <tr>
    <td>...</td>
    <td colspan="12">... Meta</td>
    <td colspan="4">Binary data ... </td>
  </tr>
  <tr>
    <td>...</td>
    <td colspan="16">... Binary data (variable length)</td>
  </tr>
</table>
For ```config.bin``` files meta is constant and binary data is gzipped xml
but this generic structure is also used as a wrapper for the firmware.
Here first two Python scripts were crated:
```
seama.py <infile> [outfile]      # verifies SEAMA header and optionally extracts the contents to outfile
devconf.py e[xtract] <infile.bin> <outfile.xml>
devconf.py r[ebuild] <infile.xml> <original.bin> <outfile.bin>
```
Sadly changing ```device/features/easysetup/enable``` in the xml
configuration to 0 only changes default site in web configuration
and doesn't prevent from using any of the Easy Setup features.