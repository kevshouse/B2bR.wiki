```mermaid
classDiagram
    class 512-byte_Boot_Sector{
      +BootLoader 446 bytes
      (Partitions(64 bytes))
      First_Partition(16 bytes)
      Second_Partition(16 bytes)
      Third_Partition(16 bytes)
      Fouth_Partition(16 bytes)
      +Boot_signature 2 bytes
    }

```