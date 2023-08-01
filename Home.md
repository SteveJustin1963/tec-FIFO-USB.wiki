Welcome to the tec-FIFO-USB wiki!


FIFO stands for "first in, first out," and it is a type of data structure that follows a specific order of operations. In the context of USB, FIFO may refer to a type of USB controller that uses a first-in, first-out buffer to manage data transfer between the USB device and the host computer. The FIFO buffer temporarily stores data before it is sent to the host or device, allowing for a more efficient transfer of data.

## DLP-USB245R 
is DLP Design’s smallest USB-to-parallel FIFO interface module and
utilizes the popular FT245R IC with FTDIChip-ID™ feature from FTDI. In addition to enabling
standard USB-to-FIFO designs, both asynchronous and synchronous bit-bang interface modes
are also available.

##  DLP-USB245R 
is a USB-to-parallel FIFO interface module that uses the FT245R chip. It allows for bidirectional data transfer between a USB device and a host computer. The USB protocol is handled entirely on the chip, and no additional firmware programming is required. The module has a data transfer rate of up to 1 Megabyte/second, and comes with a 256-byte receive buffer and 128-byte send buffer. It has two types of USB interfaces: mini USB and type A USB, and a jumper cap to switch between 3.3V and 5V voltage. The module also has a power indicator and an interface to connect to a single chip microcomputer.

## To load a program into an 8-bit machine using a USB FIFO 
(First-In-First-Out) interface, you will need a hardware interface that can connect your machine's 8-bit data bus to the USB interface. The USB FIFO will act as a bridge between your modern computer (with USB support) and the 8-bit machine, allowing you to transfer the program's binary data into the machine's memory. Here's a general outline of the process:

1. **Set up the Hardware:**
   - Obtain or build a USB FIFO interface that is compatible with your 8-bit machine's data bus. Many USB FIFO interfaces can be found online, and you might also find DIY projects for this purpose.
   - Connect the USB FIFO interface to your 8-bit machine's data bus and power supply according to its specifications. This might involve soldering or using suitable connectors.

2. **Prepare the Program Binary:**
   - Convert the program you want to load into the machine into a binary file. This file should contain the raw machine code that the 8-bit machine can directly execute. Assemble or compile your program using a suitable toolchain for your machine's architecture.

3. **Load the Program:**
   - Connect the USB FIFO interface to your modern computer via a USB port.
   - Install any necessary drivers or software provided by the USB FIFO manufacturer to enable communication between your computer and the USB FIFO.

4. **Transfer the Program:**
   - Use the provided software or write a custom program on your modern computer that communicates with the USB FIFO interface and allows you to send data.
   - Load the program binary file into the memory buffer of the USB FIFO interface.

5. **Write to 8-bit Machine's Memory:**
   - Develop a routine or program that runs on your 8-bit machine to read data from the USB FIFO interface and write it into the desired memory address where you want the program to be stored.
   - Ensure that the loading address in your 8-bit machine matches the address where you want to start executing the program.

6. **Execute the Program:**
   - Once the program is loaded into memory, start the execution of the program from the designated memory address.
   - Monitor the output or behavior of the program to ensure it is running correctly on your 8-bit machine.

It's important to note that the specific steps and implementation details might vary depending on the USB FIFO interface you're using and the architecture of your 8-bit machine. Additionally, working with low-level hardware like this requires a good understanding of both hardware and software aspects, so be cautious and ensure that you follow safety measures when interfacing with your 8-bit machine.

## explanation of "FTDI async FIFO mapped as a chunk of memory with wait states if FIFO blocks":

**FTDI:** FTDI stands for Future Technology Devices International, a company known for producing semiconductor devices and modules used in various communication interfaces, including USB.

**Async FIFO:** FIFO stands for First-In-First-Out, which is a data storage buffer that allows data to be written to and read from in a first-in-first-out order. An asynchronous FIFO operates independently of the clocks of the systems reading and writing data to it. Asynchronous means that the timing of data transfer is not synchronized to a specific clock signal.

**Mapped as a Chunk of Memory:** The FTDI async FIFO is treated as if it were a block of memory on the computer. This means that data can be written to and read from the FIFO using standard memory read and write operations. The computer interacts with the FIFO as if it were accessing regular memory locations.

**Wait States if FIFO Blocks:** In certain situations, the FIFO might become full (when writing) or empty (when reading), causing it to "block." When a FIFO is blocked, the write operation (in case of a full FIFO) or read operation (in case of an empty FIFO) cannot proceed immediately. To handle this situation, the FTDI async FIFO may introduce "wait states."

**Wait States:** Wait states are periods of time inserted by the system to allow the FIFO to become unblocked. During wait states, the CPU or microcontroller accessing the FIFO pauses its operations and waits until the FIFO is ready for data transfer again. The use of wait states ensures that the data transfer is not lost or corrupted and helps prevent data overflows or underflows in the FIFO.

In summary, the statement is describing an FTDI asynchronous FIFO that is treated as a block of memory, allowing data to be written and read using standard memory access operations. When the FIFO becomes blocked due to fullness (when writing) or emptiness (when reading), wait states are introduced to allow the FIFO to catch up, ensuring reliable and orderly data transfer. This mechanism enables efficient and reliable communication between devices using the FTDI async FIFO.

## Ref
- https://www.retrobrewcomputers.org/doku.php?id=boards:ecb:usb-fifo:start
- https://www.ecstaticlyrics.com/electronics/Z80/EEPROM_programmer/
- 

