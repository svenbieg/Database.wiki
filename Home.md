<h1>Database</h1>

> [!NOTE]
> Under construction.

<p>
This is a <a href="https://github.com/svenbieg/Clusters">Cluster</a>-based storage solution
for <a href="https://onfi.org/files/onfi_2_2-gold.pdf">ONFI</a>-devices, providing an XML-like interface.<br />
</p>
<br />

<img src="https://github.com/user-attachments/assets/e24f870d-a93b-4ea3-a34d-1c771bb7949b" width="1000" /><br />
<br />

<p>
The structure is basically the same like the <a href="https://github.com/svenbieg/Heap">Heap</a>, transported to flash-memory.
</p>
<br />

<h2>Wear-Leveling</h2>

<p>
The first 64 blocks on the device are reserved for wear-leveling.
</p>

<img src="https://github.com/user-attachments/assets/8dac05e0-ed3b-4491-904d-f7a22c617adc" width="300" /><br />

<p>
When an erase-operation fails, the bad block is added to the list and redirected.<br />
If a write-error occurs, the valid content of the bad block is copied over.
</p>
<br />

<h2>Header</h2>

<p>
The header is a node itself, stored twice in the first two blocks.
</p>

<img src="https://github.com/user-attachments/assets/6c8c7a22-2872-47f4-9ab7-6250efa48950" width="400" /><br />

> [!NOTE]
> It is the only data-structure stored twice, the database itself is protected with updates.
<br />

<h2>Roadmap</h2>

* Implementing a node that can be nested
* Node-based Cluster-implementation
* Allocation and deallocation in constant low time
* Directory and file emulation

<br />