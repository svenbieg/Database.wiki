<h1>Database</h1>

> [!NOTE]
> Under construction.

<p>
The database is the non-volatile memory of the application.<br />
</p>
<br />

<img src="https://github.com/user-attachments/assets/e24f870d-a93b-4ea3-a34d-1c771bb7949b" width="1000" /><br />
<br />

<p>
The structure is basically the same like the <a href="https://github.com/svenbieg/Heap">Heap</a>, transported to flash-memory.<br />
</p>
<br />

<h2>Header</h2>

<p>
The header is a node itself, stored twice for integrity.
</p>

<img src="https://github.com/user-attachments/assets/97eafa2a-4048-49ac-84ca-ea042db8f0fd" width="300" /><br />

> [!NOTE]
> It is the only data-structure stored twice, the database is protected with updates.
<br />

<h2>Roadmap</h2>

* Implementing a nestable node
* Block-based Cluster-implementation
* Allocation and deallocation in constant low time
* Directory and file emulation

<br />