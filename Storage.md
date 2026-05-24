<h1>Storage</h1>

<h2>Block</h2>

<p>
A block is the smallest erasable unit in flash-memory. It is divided into
<a href="https://github.com/svenbieg/Database/wiki/Storage#Page">pages</a>, the smallest readable units.<br />
Block-size varies between 128kB with 64 pages of 2kB, and 1MB with 128 pages of 8kB.<br />
</p>
<img src="https://github.com/user-attachments/assets/49af0e69-442a-4fc8-9892-62d5219e9d4a" width="250" /><br />
<br />

> [!IMPORTANT]
> The first blocks in flash-memory are used for <a href="https://github.com/svenbieg/Database/wiki/Storage#Redirection">redirection</a>.
<br />

<h2>Entry</h2>

<p>
Entries are divided into chunks which can be
<a href="https://github.com/svenbieg/Database/wiki/Storage#Skip-Bits">skipped</a> and
<a href="https://github.com/svenbieg/Database/wiki/Storage#Error-Correction">error-corrected</a> on demand.<br />
The original entry is stored in the beginning, followed by updates.
</p>
<img src="https://github.com/user-attachments/assets/0f298fc4-cb57-470b-9b42-44ce40140173" width="800" /><br />
<br />

<h2>Error-Correction</h2>

<p>
Hardware error-correction is working with 512 bytes and turned off.<br />
The CPU can calculate checksums of variable sized chunks on demand.<br />
</p>

> [!NOTE]
> It is possible to correct multiple errors in a series of bytes.

<img src="https://github.com/user-attachments/assets/a1fc95cd-208a-455d-b256-47e5992f0c91" width="200" /><br />
<br />

<h2>Page</h2>

<p>
A page is the smallest readable unit in flash-memory.<br />
Usually there is a spare-area for additional meta-data and
<a href="https://github.com/svenbieg/Database/wiki/Storage#Error-Correction">error-correction</a>.
</p>

<img src="https://github.com/user-attachments/assets/393d4f91-b1c8-4e4d-b520-e43dcadc0881" width="800" /><br />
<p>
The database stores <a href="https://github.com/svenbieg/Database/wiki/Storage#Skip-Bits">skip-bits</a> as meta-data if possible. 
</p>
<br />

<h2>Redirection</h2>

<p>
The first 4 blocks in flash-memory are used for redirection.

> [!IMPORTANT]
> When a write-error occurs in the backup-process after power-loss,<br />
> the bad block is copied and redirected for the time of the backup.

</p>
<img src="https://github.com/user-attachments/assets/b08374e8-6a44-4398-88f8-27c59b22c778" width="400" /><br />
<br />

<p>
The database can then allocate a new block and do a permanent redirection.
</p>
<br />

<h2>Reversed Volume</h2>

<p>
On embedded OTA devices the database can be stored backwards.<br />
When You change the partition size of the application, user-data is still valid.
</p>

```cpp
auto volume=ReversedVolume<SpiFlash>::Create(spi_host);
```
<img src="https://github.com/user-attachments/assets/f2f901b7-99e3-4130-8c23-8585002e81d8" width="400" /><br />
<br />

<h2>Skip-Bits</h2>

<p>
In NAND flash-memory it is possible to clear single bits without erasing the block.<br />
The database stores a skip-bit for each page and each chunk of an
<a href="https://github.com/svenbieg/Database/wiki/Storage#Entry">entry</a>.<br />
</p>
<img src="https://github.com/user-attachments/assets/6d2570ea-9bcf-4ce4-b114-999c67d09345" width="300" /><br />
<br />

> [!IMPORTANT]
> Skip-bits are not
> <a href="https://github.com/svenbieg/Database/wiki/Storage#Error-Correction">error-corrected</a>,
> the entry can still be restored if there is an error.

<br />
