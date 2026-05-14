<h1>Storage</h1>

<h2>Error-Correction</h2>

<p>
The CPU is calculating checksums of variable sized blocks in rows and columns.<br />
It is possible to correct multiple errors in a series of bytes.
</p>

> [!NOTE]
> Hardware error-correction is working with 512 bytes and has to be turned off.

<img src="https://github.com/user-attachments/assets/a1fc95cd-208a-455d-b256-47e5992f0c91" width="300" /><br />
<br />

<h2>Reliable Volume</h2>

<p>
The first blocks on the device can be reserved for wear-leveling.
</p>

```cpp
auto volume=ReliableVolume<SpiFlash>::Create(FileCreateMode::OpenAlways, 64, spi_host);
```

<img src="https://github.com/user-attachments/assets/8dac05e0-ed3b-4491-904d-f7a22c617adc" width="300" /><br />

<p>
When an erase-operation fails, the bad block is added to the list and redirected.<br />
If a write-error occurs, the valid content of the bad block is copied over.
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
<img src="https://github.com/user-attachments/assets/a94bf133-d612-411b-941f-17692acfb1cd" width="400" /><br />
<br />

<h2>Embedded Volume</h2>

<p>
The embedded volume is a combination of reversed and reliable.
</p>

```cpp
auto volume=EmbeddedVolume<SpiFlash>::Create(FileCreateMode::OpenAlways, 64, spi_host);
```


<br />

