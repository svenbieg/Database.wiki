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

<h2>Creation</h2>

<p>
To create a database You need to implement a <b>Storage::Volume</b>.
</p>

```cpp
class Volume: public Object
{
public:
	// Common
	virtual VOID Erase(UINT64 Offset, UINT Size)=0;
	virtual WORD GetAlignment()=0;
	virtual UINT GetBlockSize()=0;
	virtual UINT GetPageSize()=0;
	virtual UINT64 GetSize()=0;
	virtual VOID Read(UINT64 Position, VOID* Buffer, SIZE_T Size)=0;
	virtual VOID SetSize(UINT64 Size)=0;
	virtual VOID Write(UINT64 Position, VOID const* Buffer, SIZE_T Size)=0;
};
```
<p>
You can activate <a href="https://github.com/svenbieg/Database/wiki/Storage#reliable-volume">wear-leveling</a>
and <a href="https://github.com/svenbieg/Database/wiki/Storage#reversed-volume">reversal</a> on it when needed.
</p>
<br />

<h2>Header</h2>

<p>
The header is a node itself, stored twice in the first two blocks.
</p>

<img src="https://github.com/user-attachments/assets/6c8c7a22-2872-47f4-9ab7-6250efa48950" width="400" /><br />

> [!NOTE]
> It is the only data-structure stored twice, the database is protected with updates.
<br />

<h2>Roadmap</h2>

* Implementing a nestable node
* Block-based Cluster-implementation
* Allocation and deallocation in constant low time
* Directory and file emulation

<br />