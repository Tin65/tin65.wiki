# How Devices Work

Devices in the emulator work as a single class that only has a few methods and fields.

```ts
export interface Device {
    occupies: [number, number][];
    priority: PriorityEnum;
    useLocalReads: boolean;
   
    onLocalRead(rw: ReadWriteEnum, addr: number, data: number): number;
    onGlobalRead(rw: ReadWriteEnum, addr: number, data: number): number;

    set(addr: number, data: number): void;
    get(addr: number): number;
}
```