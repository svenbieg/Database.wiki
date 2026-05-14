<h1>Storage</h1>

<h2>Error-Correction</h2>

<p>
Hardware error-correction is working with 512 bytes and turned off.<br />
The CPU can calculate checksums of variable sized blocks on demand.<br />
</p>

> [!NOTE]
> It is possible to correct multiple errors in a series of bytes.

<img src="https://github.com/user-attachments/assets/a1fc95cd-208a-455d-b256-47e5992f0c91" width="300" /><br />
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

