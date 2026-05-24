<h1>Database</h1>

> [!NOTE]
> Under construction.

<p>
The database is the non-volatile memory of the application.<br />
</p>
<br />

<img src="https://github.com/user-attachments/assets/820775c2-a448-4e91-a3fc-936795c84c57" width="1000" /><br />
<br />

<p>
The structure is basically the same like the <a href="https://github.com/svenbieg/Heap">Heap</a>, transported to flash-memory.<br />
</p>
<br />

<h2>Header</h2>

<p>
The header is a node, stored twice for integrity.
</p>

<img src="https://github.com/user-attachments/assets/5f4b3cea-dafb-4149-8187-c923b2a3d98e" width="300" /><br />

> [!NOTE]
> It is the only data-structure stored twice, the database is protected with backups.
<br />

<h2>Roadmap</h2>

* Implementing a nestable node
* Block-based Cluster-implementation
* Allocation and deallocation in constant low time
* Directory and file emulation

<br />