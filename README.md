## 1. Character Count Framing

**Aim:** Implement the framing method using Character Count.

### C Program

```c
#include <stdio.h>
#include <string.h>

int main()
{
    char data[100];
    int length, i;

    printf("Enter the data: ");
    scanf("%99s", data);

    length = strlen(data) + 1;

    printf("\nCharacter Count Framing:\n");
    printf("Frame: %d", length);

    for (i = 0; data[i] != '\0'; i++)
    {
        printf(" %c", data[i]);
    }

    printf("\nTotal frame length: %d bytes\n", length);

    return 0;
}
```

### Sample Output

```text
Enter the data: HELLO

Character Count Framing:
Frame: 6 H E L L O
Total frame length: 6 bytes
```

---

## 2. Bit Stuffing

**Aim:** Implement the framing method using Bit Stuffing.

### C Program

```c
#include <stdio.h>
#include <string.h>

int main()
{
    char data[100], stuffed[200];
    int i, j = 0, count = 0;

    printf("Enter the data bits: ");
    scanf("%99s", data);

    for (i = 0; data[i] != '\0'; i++)
    {
        if (data[i] != '0' && data[i] != '1')
        {
            printf("Invalid input!\n");
            return 1;
        }

        stuffed[j++] = data[i];

        if (data[i] == '1')
        {
            count++;

            if (count == 5)
            {
                stuffed[j++] = '0';
                count = 0;
            }
        }
        else
        {
            count = 0;
        }
    }

    stuffed[j] = '\0';

    printf("\nOriginal Data : %s", data);
    printf("\nStuffed Data  : %s", stuffed);
    printf("\nFramed Data   : 01111110%s01111110\n", stuffed);

    return 0;
}
```

### Sample Output

```text
Enter the data bits: 111110111111

Original Data : 111110111111
Stuffed Data  : 11111001111101
Framed Data   : 011111101111100111110101111110
```

---

## 3. Character Stuffing

**Aim:** Implement the framing method using Character Stuffing.

### C Program

```c
#include <stdio.h>

int main()
{
    char data[100], stuffed[202];
    char FLAG = 'F', ESC = 'E';
    int i, j = 0;

    printf("Enter the data: ");
    scanf("%99s", data);

    stuffed[j++] = FLAG;

    for (i = 0; data[i] != '\0'; i++)
    {
        if (data[i] == FLAG || data[i] == ESC)
        {
            stuffed[j++] = ESC;
        }

        stuffed[j++] = data[i];
    }

    stuffed[j++] = FLAG;
    stuffed[j] = '\0';

    printf("\nOriginal Data : %s", data);
    printf("\nStuffed Frame : %s\n", stuffed);

    return 0;
}
```

### Sample Output

```text
Enter the data: ABFCDE

Original Data : ABFCDE
Stuffed Frame : FABEFCDEF
```

---

## 4. Cyclic Redundancy Check (CRC)

**Aim:** Implement Error Detection using CRC.

### C Program

```c
#include <stdio.h>
#include <string.h>

int main()
{
    char data[100], gen[30], temp[130], crc[30];
    int i, j, n, m;

    printf("Enter data bits: ");
    scanf("%99s", data);

    printf("Enter generator polynomial: ");
    scanf("%29s", gen);

    n = strlen(data);
    m = strlen(gen);

    if (m < 2)
    {
        printf("Invalid generator polynomial!\n");
        return 1;
    }

    strcpy(temp, data);

    for (i = 0; i < m - 1; i++)
    {
        temp[n + i] = '0';
    }

    temp[n + m - 1] = '\0';

    for (i = 0; i < n; i++)
    {
        if (temp[i] == '1')
        {
            for (j = 0; j < m; j++)
            {
                temp[i + j] =
                    (temp[i + j] == gen[j]) ? '0' : '1';
            }
        }
    }

    for (i = 0; i < m - 1; i++)
    {
        crc[i] = temp[n + i];
    }

    crc[m - 1] = '\0';

    printf("\nOriginal Data: %s", data);
    printf("\nCRC Remainder: %s", crc);
    printf("\nTransmitted Frame: %s%s\n", data, crc);

    return 0;
}
```

### Sample Output

```text
Enter data bits: 1101
Enter generator polynomial: 1011

Original Data: 1101
CRC Remainder: 001
Transmitted Frame: 1101001
```

---

## 5. Hamming Code

**Aim:** Implement Error Detection and Correction using Hamming Code.

### C Program

```c
#include <stdio.h>

int main()
{
    int h[8] = {0};
    int d1, d2, d3, d4;
    int p1, p2, p4;
    int i, error;

    printf("Enter 4 data bits: ");
    scanf("%1d%1d%1d%1d", &d1, &d2, &d3, &d4);

    h[3] = d1;
    h[5] = d2;
    h[6] = d3;
    h[7] = d4;

    h[1] = h[3] ^ h[5] ^ h[7];
    h[2] = h[3] ^ h[6] ^ h[7];
    h[4] = h[5] ^ h[6] ^ h[7];

    printf("\nGenerated Hamming Code: ");

    for (i = 1; i <= 7; i++)
    {
        printf("%d", h[i]);
    }

    printf("\nEnter received 7-bit code: ");

    for (i = 1; i <= 7; i++)
    {
        scanf("%1d", &h[i]);
    }

    p1 = h[1] ^ h[3] ^ h[5] ^ h[7];
    p2 = h[2] ^ h[3] ^ h[6] ^ h[7];
    p4 = h[4] ^ h[5] ^ h[6] ^ h[7];

    error = p1 + (p2 * 2) + (p4 * 4);

    printf("\nSyndrome: %d", error);

    if (error == 0)
    {
        printf("\nNo error detected.\n");
    }
    else
    {
        printf("\nError detected at position: %d", error);

        h[error] = h[error] ^ 1;

        printf("\nCorrected Hamming Code: ");

        for (i = 1; i <= 7; i++)
        {
            printf("%d", h[i]);
        }

        printf("\n");
    }

    return 0;
}
```

### Sample Output

```text
Enter 4 data bits: 1011

Generated Hamming Code: 0110011
Enter received 7-bit code: 0110011

Syndrome: 0
No error detected.
```

---

## 6. Classful IP Addressing

**Aim:** Implement Classful IP Addressing and identify the IP address class.

### C Program

```c
#include <stdio.h>

int main()
{
    int a, b, c, d;

    printf("Enter IP Address (e.g. 192.168.1.10): ");
    scanf("%d.%d.%d.%d", &a, &b, &c, &d);

    if (a < 0 || a > 255 || b < 0 || b > 255 ||
        c < 0 || c > 255 || d < 0 || d > 255)
    {
        printf("Invalid IP Address!\n");
        return 0;
    }

    printf("\nIP Address: %d.%d.%d.%d\n", a, b, c, d);

    if (a >= 1 && a <= 126)
    {
        printf("Class: A\n");
        printf("Default Subnet Mask: 255.0.0.0\n");
        printf("Network Bits: 8\nHost Bits: 24\n");
    }
    else if (a == 127)
    {
        printf("Class: A (Loopback Range)\n");
    }
    else if (a >= 128 && a <= 191)
    {
        printf("Class: B\n");
        printf("Default Subnet Mask: 255.255.0.0\n");
        printf("Network Bits: 16\nHost Bits: 16\n");
    }
    else if (a >= 192 && a <= 223)
    {
        printf("Class: C\n");
        printf("Default Subnet Mask: 255.255.255.0\n");
        printf("Network Bits: 24\nHost Bits: 8\n");
    }
    else if (a >= 224 && a <= 239)
    {
        printf("Class: D (Multicast)\n");
    }
    else
    {
        printf("Class: E (Experimental/Reserved)\n");
    }

    return 0;
}
```

### Sample Output

```text
Enter IP Address (e.g. 192.168.1.10): 192.168.1.10

IP Address: 192.168.1.10
Class: C
Default Subnet Mask: 255.255.255.0
Network Bits: 24
Host Bits: 8
```

---

## 7. Classless IP Addressing (CIDR)

**Aim:** Implement Classless IP Addressing using CIDR notation.

### C Program

```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

int main()
{
    unsigned int a, b, c, d, prefix;
    uint32_t ip, mask, network, broadcast;
    uint64_t totalHosts;

    printf("Enter IP Address (e.g. 192.168.1.10): ");
    scanf("%u.%u.%u.%u", &a, &b, &c, &d);

    printf("Enter CIDR Prefix (0-32): ");
    scanf("%u", &prefix);

    if (a > 255 || b > 255 || c > 255 ||
        d > 255 || prefix > 32)
    {
        printf("Invalid IP Address or Prefix!\n");
        return 0;
    }

    ip = ((uint32_t)a << 24) |
         ((uint32_t)b << 16) |
         ((uint32_t)c << 8) | d;

    if (prefix == 0)
        mask = 0;
    else
        mask = UINT32_MAX << (32 - prefix);

    network = ip & mask;
    broadcast = network | (~mask);

    totalHosts = UINT64_C(1) << (32 - prefix);

    printf("\n--- CLASSLESS IP ADDRESSING ---\n");

    printf("IP Address        : %u.%u.%u.%u\n",
           a, b, c, d);

    printf("CIDR Prefix       : /%u\n", prefix);

    printf("Subnet Mask       : %" PRIu32 ".%" PRIu32
           ".%" PRIu32 ".%" PRIu32 "\n",
           (mask >> 24) & 255,
           (mask >> 16) & 255,
           (mask >> 8) & 255,
           mask & 255);

    printf("Network Address   : %" PRIu32 ".%" PRIu32
           ".%" PRIu32 ".%" PRIu32 "\n",
           (network >> 24) & 255,
           (network >> 16) & 255,
           (network >> 8) & 255,
           network & 255);

    printf("Broadcast Address : %" PRIu32 ".%" PRIu32
           ".%" PRIu32 ".%" PRIu32 "\n",
           (broadcast >> 24) & 255,
           (broadcast >> 16) & 255,
           (broadcast >> 8) & 255,
           broadcast & 255);

    printf("Total Addresses   : %" PRIu64 "\n", totalHosts);

    if (prefix <= 30)
        printf("Usable Host Addresses: %" PRIu64 "\n",
               totalHosts - 2);
    else if (prefix == 31)
        printf("Usable Addresses: 2 (Point-to-Point)\n");
    else
        printf("Usable Addresses: 1\n");

    return 0;
}
```

### Sample Output

```text
Enter IP Address (e.g. 192.168.1.10): 192.168.1.10
Enter CIDR Prefix (0-32): 24

--- CLASSLESS IP ADDRESSING ---
IP Address        : 192.168.1.10
CIDR Prefix       : /24
Subnet Mask       : 255.255.255.0
Network Address   : 192.168.1.0
Broadcast Address : 192.168.1.255
Total Addresses   : 256
Usable Host Addresses: 254
```

---

## 8. Sliding Window Protocol

**Aim:** Write a C program to simulate the Sliding Window Protocol.

### C Program

```c
#include <stdio.h>

int main()
{
    int frames, window, i, j;

    printf("Enter the number of frames: ");
    scanf("%d", &frames);

    printf("Enter the window size: ");
    scanf("%d", &window);

    if (frames <= 0 || window <= 0)
    {
        printf("Invalid input!\n");
        return 0;
    }

    printf("\n--- SLIDING WINDOW PROTOCOL ---\n");

    i = 1;

    while (i <= frames)
    {
        printf("\nSending frames:\n");

        for (j = i; j < i + window && j <= frames; j++)
        {
            printf("Sender: Sending Frame %d\n", j);
        }

        for (j = i; j < i + window && j <= frames; j++)
        {
            printf("Receiver: ACK %d received\n", j);
        }

        printf("Window slides forward.\n");

        i = i + window;
    }

    printf("\nAll frames transmitted successfully!\n");

    return 0;
}
```

### Sample Output

```text
Enter the number of frames: 5
Enter the window size: 3

--- SLIDING WINDOW PROTOCOL ---

Sending frames:
Sender: Sending Frame 1
Sender: Sending Frame 2
Sender: Sending Frame 3
Receiver: ACK 1 received
Receiver: ACK 2 received
Receiver: ACK 3 received
Window slides forward.

Sending frames:
Sender: Sending Frame 4
Sender: Sending Frame 5
Receiver: ACK 4 received
Receiver: ACK 5 received
Window slides forward.

All frames transmitted successfully!
```

---

## 9. TCP Client-Server Application

**Aim:** Implement TCP Client-Server Communication using Socket Programming.

### Program 1: TCP Server

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>

int main()
{
    int server_fd, client_fd;
    struct sockaddr_in server, client;
    char buffer[1024];
    socklen_t len = sizeof(client);
    int n;

    server_fd = socket(AF_INET, SOCK_STREAM, 0);

    if (server_fd < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    memset(&server, 0, sizeof(server));

    server.sin_family = AF_INET;
    server.sin_addr.s_addr = INADDR_ANY;
    server.sin_port = htons(8080);

    if (bind(server_fd, (struct sockaddr *)&server,
             sizeof(server)) < 0)
    {
        perror("Bind failed");
        close(server_fd);
        return 1;
    }

    listen(server_fd, 5);

    printf("TCP Server is waiting for connection...\n");

    client_fd = accept(server_fd,
                       (struct sockaddr *)&client, &len);

    if (client_fd < 0)
    {
        perror("Accept failed");
        close(server_fd);
        return 1;
    }

    printf("Client connected successfully!\n");

    int total = 0;

    while ((n = recv(client_fd, buffer + total,
                     sizeof(buffer) - 1 - total, 0)) > 0)
    {
        total += n;

        if (total == sizeof(buffer) - 1)
            break;
    }

    buffer[total] = '\0';

    printf("Message from client: %s\n", buffer);

    strcpy(buffer, "Hello Client! Message received.");

    send(client_fd, buffer, strlen(buffer), 0);

    printf("Reply sent to client.\n");

    close(client_fd);
    close(server_fd);

    return 0;
}
```

### Program 2: TCP Client

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>

int main()
{
    int sock;
    struct sockaddr_in server;
    char buffer[1024];
    int n;

    sock = socket(AF_INET, SOCK_STREAM, 0);

    if (sock < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    memset(&server, 0, sizeof(server));

    server.sin_family = AF_INET;
    server.sin_port = htons(8080);
    server.sin_addr.s_addr = inet_addr("127.0.0.1");

    if (connect(sock, (struct sockaddr *)&server,
                sizeof(server)) < 0)
    {
        perror("Connection failed");
        close(sock);
        return 1;
    }

    printf("Connected to TCP Server.\n");

    strcpy(buffer, "Hello Server!");

    send(sock, buffer, strlen(buffer), 0);

    printf("Message sent to server.\n");

    shutdown(sock, SHUT_WR);

    memset(buffer, 0, sizeof(buffer));

    n = recv(sock, buffer, sizeof(buffer) - 1, 0);

    if (n > 0)
        buffer[n] = '\0';

    printf("Reply from server: %s\n", buffer);

    close(sock);

    return 0;
}
```

### Sample Output

**Terminal 1 – TCP Server**

```text
TCP Server is waiting for connection...
Client connected successfully!
Message from client: Hello Server!
Reply sent to client.
```

**Terminal 2 – TCP Client**

```text
Connected to TCP Server.
Message sent to server.
Reply from server: Hello Client! Message received.
```

### How to Run

1. Save the programs as `server.c` and `client.c`.
2. Compile both programs:

```bash
gcc server.c -o server
gcc client.c -o client
```

3. Open Terminal 1 and run:

```bash
./server
```

4. Open Terminal 2 and run:

```bash
./client
```

---

## 10. UDP Client-Server Application

**Aim:** Implement UDP Client-Server Communication using Socket Programming.

### Program 1: UDP Server

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>

int main()
{
    int sock;
    struct sockaddr_in server, client;
    char buffer[1024];
    socklen_t len = sizeof(client);
    int n;

    sock = socket(AF_INET, SOCK_DGRAM, 0);

    if (sock < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    memset(&server, 0, sizeof(server));

    server.sin_family = AF_INET;
    server.sin_addr.s_addr = INADDR_ANY;
    server.sin_port = htons(8081);

    if (bind(sock, (struct sockaddr *)&server,
             sizeof(server)) < 0)
    {
        perror("Bind failed");
        close(sock);
        return 1;
    }

    printf("UDP Server is waiting for message...\n");

    memset(buffer, 0, sizeof(buffer));

    n = recvfrom(sock, buffer, sizeof(buffer) - 1, 0,
                 (struct sockaddr *)&client, &len);

    if (n < 0)
    {
        perror("Receive failed");
        close(sock);
        return 1;
    }

    buffer[n] = '\0';

    printf("Message from client: %s\n", buffer);

    strcpy(buffer, "Hello Client! UDP message received.");

    sendto(sock, buffer, strlen(buffer), 0,
           (struct sockaddr *)&client, len);

    printf("Reply sent to client.\n");

    close(sock);

    return 0;
}
```

### Program 2: UDP Client

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>

int main()
{
    int sock;
    struct sockaddr_in server;
    char buffer[1024];
    socklen_t len = sizeof(server);
    int n;

    sock = socket(AF_INET, SOCK_DGRAM, 0);

    if (sock < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    memset(&server, 0, sizeof(server));

    server.sin_family = AF_INET;
    server.sin_port = htons(8081);
    server.sin_addr.s_addr = inet_addr("127.0.0.1");

    strcpy(buffer, "Hello UDP Server!");

    sendto(sock, buffer, strlen(buffer), 0,
           (struct sockaddr *)&server, len);

    printf("Message sent to UDP Server.\n");

    memset(buffer, 0, sizeof(buffer));

    n = recvfrom(sock, buffer, sizeof(buffer) - 1, 0,
                 (struct sockaddr *)&server, &len);

    if (n < 0)
    {
        perror("Receive failed");
        close(sock);
        return 1;
    }

    buffer[n] = '\0';

    printf("Reply from server: %s\n", buffer);

    close(sock);

    return 0;
}
```

### Sample Output

**Terminal 1 – UDP Server**

```text
UDP Server is waiting for message...
Message from client: Hello UDP Server!
Reply sent to client.
```

**Terminal 2 – UDP Client**

```text
Message sent to UDP Server.
Reply from server: Hello Client! UDP message received.
```

### How to Run

1. Save as `udp_server.c` and `udp_client.c`.
2. Compile both programs:

```bash
gcc udp_server.c -o udp_server
gcc udp_client.c -o udp_client
```

3. Open Terminal 1:

```bash
./udp_server
```

4. Open Terminal 2:

```bash
./udp_client
```
