# Descriptor
## Device Descriptor / IAD
As NCM is a subtype of CDC, the device descriptor looks the same

| Field | Value | Meaning |
| - | - | - |
| Class | 0x02 | Communication Device Class |
| SubClass | 0x00 | Refer to interface for value |
| Protocol | 0x00 | Refer to interface for value |

**Attention:**
When using an IAD, you'll need to define the SubClass & Protocol correctly (ie. as in the control interface) and can't defer the resolution to the interface.

## Interfaces
Similar to CDC, we need two Interfaces. One for configuration and status commands and the other for communication. In addition, the data interface needs to have two modes, one for normal communication and one without endpoints when it is shut down.

### Control Interface
| Field | Value | Meaning |
| - | - | - |
| Class | 0x02 | CDC |
| SubClass | 0x0D | This is an NCM device |
| Protocol | 0x00 | No encapsulated commands supported |

### Functional Descriptors
Just like a regular CDC device, this interface needs a functional descriptor to define the network capabilities and configuration.

#### Header Functional Descriptor
Source: CDC120, Table 15 \
This header is the same for all CDC functional descriptors

| Field | Size | Value | Meaning |
| - | - | - | - |
| Length | 1 | 5 | Length of the Header descriptor |
| Descriptor Type | 1 | 0x24 | This descriptor belongs to an interface descriptor |
| Descriptor Subtype | 1 | 0x00 | This is a header descriptor |
| CDC-Version | 2 | 0x0110 | Version 1.1 of the CDC definition |

#### Union Descriptor
Source: CDC120, Table 16 \
This descriptor combines several interfaces into one functionality, in our case the notification and data interface.

| Field | Size | Value | Meaning |
|-|-|-|-|
| Length | 1 | 5 | |
| Descriptor Type | 1 | 0x24 | This descriptor belongs to an interface |
| Descriptor SubType | 1 | 0x06 | This is a Union functional descriptor |
| Management Interface ID | 1 | 0x00 | The ID of this interface, which contains all the declaration stuff and management endpoints |
| Subinterface ID | 1 | 0x01 | The ID of the Data Interface that belongs to this CDC-Instance |

#### Ethernet Descriptor
Source: ECM120, Table 3 \
This descriptor defines general ethernet capabilities and where to find the mac-address

| Field | Size | Value | Meaning |
|-|-|-|-|
| Length | 1 | 13 | |
| Descriptor Type | 1 | 0x24 | This descriptor belongs to an interface |
| Descriptor SubType | 1 | 0x0F | This is an ethernet functional descriptor |
| MAC-Address | 1 | 20 | The string index where to find the mac-address |
| Ethernet Statistics | 4 | 0 | A bitmap of statistics that the device will keep track of |
| Max Segment Size | 2 | 1514 | The maximum segment size this device can handle |
| Number of MC Filters | 2 | 0 | The number of supported multicast filters on this device |
| Number of Power Filters | 1 | 0 | The number of supported filters for causing a wake-up on the host |

#### NCM Descriptor
Source: NCM10, Table 5-2 \
Defines some NCM specific functions and capabilities

| Field | Size | Value | Meaning |
|-|-|-|-|
| Length | 1 | 6 | |
| Descriptor Type | 1 | 0x24 | This descriptor belongs to an interface |
| Descriptor SubType | 1 | 0x1A | This is an ethernet functional descriptor |
| NCM Version | 2 | 0x0100 | The version of NCM that is supported |
| Network Capabilities | 1 | 0b10000 | A bitmap of different functions this device may support. In this case we support 8 bytes for the InputSize-Request instead of just 4 |

#### Endpoints
The Control Interface needs one Notification Interrupt IN-Endpoint.

### Data Interface
The Data-Interface needs two alternate modes, one without endpoints and one with an Bulk-IN & -OUT Endpoint.

| Field | Value | Meaning |
| - | - | - |
| Class | 0x0A | Data Interface Class |
| SubClass | 0x00 | Unused |
| Protocol | 0x01 | This is a Network-Transfer-Block |

#### Endpoints
The second Data Interface needs an IN- and an OUT-Endpoint of type Bulk.

## Complete Descriptor
Here is an example of a complete working descriptor

<details>
<summary>Descriptor Configuration</summary>

```C
static const USB_DESCRIPTOR_DEVICE DeviceDescriptor = {
    .Length = 18,
    .Type = 0x01,
    .USBVersion = 0x0200,
    .DeviceClass = 0x02,
    .DeviceSubClass = 0x00,
    .DeviceProtocol = 0x00,
    .MaxPacketSize = 64,
    .VendorID = 0x16C0,
    .ProductID = 0x088B,
    .DeviceVersion = 0x0100,
    .strManufacturer = 1,
    .strProduct = 2,
    .strSerialNumber = 3,
    .Configurations = 1};

static const USB_DESCRIPTOR_CONFIG ConfigDescriptor = {
    .Length = 9,
    .Type = 0x02,
    .TotalLength = 86,
    .Interfaces = 2,
    .ConfigurationID = 1,
    .strConfiguration = 0,
    .Attributes = (1 << 7),
    .MaxPower = 50};

static const USB_DESCRIPTOR_INTERFACE NCMInterface = {
    .Length = 9,
    .Type = 0x04,
    .InterfaceID = 0,
    .AlternateID = 0,
    .Endpoints = 1,
    .Class = 0x02,
    .SubClass = 0x0D,
    .Protocol = 0x00,
    .strInterface = 4};

static const USB_DESC_FUNC_HEADER FuncHeader = {
    .Length = 5,
    .Type = CS_INTERFACE,
    .SubType = FUNC_HEADER,
    .CDCVersion = 0x0110};

static const USB_DESC_FUNC_UNION1 FuncUnion = {
    .Length = 5,
    .Type = CS_INTERFACE,
    .SubType = FUNC_UNION,
    .ControlInterface = 0,
    .SubInterface0 = 1};

static const USB_DESC_FUNC_ECM FuncETH = {
    .Length = 13,
    .Type = CS_INTERFACE,
    .SubType = FUNC_ECM,
    .MaxSegmentSize = 1514,
    .strMacAddress = 20};

static const USB_DESC_FUNC_NCM FuncNCM = {
    .Length = 6,
    .Type = CS_INTERFACE,
    .SubType = FUNC_NCM,
    .NcmVersion = 0x0100,
    .NetworkCapabilities = 0b10000};

static const USB_DESCRIPTOR_INTERFACE DataInterfaces[2] = {
    {
        .Length = 9,
        .Type = 0x04,
        .InterfaceID = 1,
        .AlternateID = 0,
        .Endpoints = 0,
        .Class = 0x0A,
        .SubClass = 0x00,
        .Protocol = 0x01,
        .strInterface = 0,
    },
    {.Length = 9,
     .Type = 0x04,
     .InterfaceID = 1,
     .AlternateID = 1,
     .Endpoints = 2,
     .Class = 0x0A,
     .SubClass = 0x00,
     .Protocol = 0x01,
     .strInterface = 0}};

static const USB_DESCRIPTOR_ENDPOINT Endpoints[3] = {
    {.Length = 7,  // EP 1 for Control Interface 0: IN
     .Type = 0x05,
     .Address = (1 << 7) | 1,
     .Attributes = 0x03,
     .MaxPacketSize = 16,
     .Interval = 50},
    {.Length = 7,  // EP 2 for Data Interface 1: OUT
     .Type = 0x05,
     .Address = 2,
     .Attributes = 0x02,
     .MaxPacketSize = 64,
     .Interval = 0},
    {.Length = 7,  // EP 2 for Data Interface 1: IN
     .Type = 0x05,
     .Address = (1 << 7) | 2,
     .Attributes = 0x02,
     .MaxPacketSize = 64,
     .Interval = 0}};

char *USB_GetConfigDescriptor(short *length) {
    if (ConfigurationBuffer[0] == 0) {
        short offset = 0;
        AddToDescriptor(&ConfigDescriptor, &offset);
        AddToDescriptor(&NCMInterface, &offset);
        AddToDescriptor(&FuncHeader, &offset);
        AddToDescriptor(&FuncUnion, &offset);
        AddToDescriptor(&FuncETH, &offset);
        AddToDescriptor(&FuncNCM, &offset);
        AddToDescriptor(&Endpoints[0], &offset);
        AddToDescriptor(&DataInterfaces[0], &offset);
        AddToDescriptor(&DataInterfaces[1], &offset);
        AddToDescriptor(&Endpoints[1], &offset);
        AddToDescriptor(&Endpoints[2], &offset);
    }

    *length = sizeof(ConfigurationBuffer);
    return ConfigurationBuffer;
}

char *USB_GetString(char index, short lcid, short *length) {
    // Strings need to be in unicode (thus prefixed with u"...")
    // The length is double the character count + 2 — or use VSCode which will show the number of bytes on hover
    if (index == 1) {
        *length = 20;
        return u"Housemade";
    } else if (index == 2) {
        *length = 12;
        return u"ArtNet-Node";
    } else if (index == 3) {
        *length = 22;
        return u"01234-6786";
    } else if (index == 4) {
        *length = 28;
        return u"DMX Interface";
    } else if (index == 20) { // MAC-Address of the Host-side interface
        *length = 26;
        return u"445BBD24A371";
    }

    return 0;
}
```
</details>

## The NCM-Device Class
The NCM-Class requires three communications:
1. Advertising the NCM-Memory management using a Setup-Packet
2. Advertising the LinkState using the notification endpoint
3. The actual NCM-Communication

### NCM-Capabilities
Let's start with the definition of the response which we'll put into `ncm_device.h` (As usual, all usb structs need to be `#pragma pack(1)`-ed)
```C
#define NCM_GET_NTB_PARAMETERS 0x80

// NCM10 Table 6-3
typedef struct {
    unsigned short Length;
    unsigned short NtbFormatsSupported;
    unsigned int NtbInMaxSize;
    unsigned short NdpInDivisor;
    unsigned short NdpInPayloadRemainder;
    unsigned short NdpInAlignment;
    unsigned short _reserved;
    unsigned int NtbOutMaxSize;
    unsigned short NdpOutDivisior;
    unsigned short NdpOutPayloadRemainder;
    unsigned short NdpOutAlignment;
    unsigned short NtbOutMaxDatagrams;
} USB_NTB_PARAMS;
```

For a detailed explanation, see Chapter 6.2.1 in the NCM spec. TLDR; `NtbFormatsSupported` tells the host how big an NCM packet can be at most. We are a small device, so we only support 16bit packets. The rest of the parameters control the data alignment inside a NCM-packet for the in & output. (In = Device to Host, Out = Host to Device). To not care about alignment too much, set `Divisor`, `Remainder` and `Alignment` to `1`, `0` and `4`. Be aware that the host will reject your packets if they don't match your own alignment rules.

Next we'll put the specific parameters inside `ncm_device.c`
```C
static const USB_NTB_PARAMS ntb_params = {
    .Length = 0x1C,
    .NtbFormatsSupported = 0b01,
    .NtbInMaxSize = 2048,
    .NdpInDivisor = 1,
    .NdpInPayloadRemainder = 0,
    .NdpInAlignment = 4,

    .NtbOutMaxSize = 2048,
    .NdpOutDivisior = 1,
    .NdpOutPayloadRemainder = 0,
    .NdpOutAlignment = 4,

    .NtbOutMaxDatagrams = 10};
```

And lastly, we will respond to the matching setup packet
```C
char NCM_SetupPacket(USB_SETUP_PACKET *setup, char *data, short length) {
    switch (setup->Request) {
    case NCM_GET_NTB_PARAMETERS: {
        USB_Transmit(0, &ntb_params, sizeof(USB_NTB_PARAMS));
        return USB_OK;
        break;
    }
    }

    return USB_ERR;
}
```

### Notifications
The Notifications endpoint will notify the host if the ethernet device goes up or down and when the linkspeed changes. The detailed sequence of steps is laid out in the NCM-Document, chapter 7.1
- If the device does not send anything, it is assumed to be "unplugged"
- To "unplug" a device, you'll have to send a `Network Connection`-Packet telling the system that the device is "unplugged"
- To "plug in" a device, first send a `Speed Change`-Notification to announce the new speed followed by a `Network Connection` telling the host that the device is now "plugged in"

First, we'll need the data structure for the SpeedChange-packets, as well as a little state machine to send two control packets in order. We'll put them again in `ncm_device.h`
```C
// CDC120 6.3.3
typedef struct {
    USB_SETUP_PACKET SetupPacket;
    unsigned int DlBitRate;
    unsigned int UlBitRate;
} USB_NCM_SPEEDDATA;

typedef struct NCM_CtrlTxInfo NCM_CtrlTxInfo;

struct NCM_CtrlTxInfo {
    char *buffer;
    unsigned short length;
    NCM_CtrlTxInfo *next;
};
```

Next, we will define all the states we need in the `ncm_device.c` together with the order in which they should be sent:

```C
// Control Transmissions for LinkUp & LinkDown
static const USB_NCM_SPEEDDATA nwSpeedChange = {
    .SetupPacket.RequestType = 0b10100001,
    .SetupPacket.Request = NCM_NETWORK_SPEEDCHANGE,
    .SetupPacket.Value = 0,
    .SetupPacket.Index = 1,
    .SetupPacket.Length = 8,
    .DlBitRate = 1000 * 1000,
    .UlBitRate = 1000 * 1000};
static const USB_SETUP_PACKET nwConnected = {
    .RequestType = 0b10100001,
    .Request = NCM_NETWORK_CONNECTION,
    .Value = 1,
    .Index = 1,
    .Length = 0};
static const USB_SETUP_PACKET nwDisconnected = {
    .RequestType = 0b10100001,
    .Request = NCM_NETWORK_CONNECTION,
    .Value = 0,
    .Index = 1,
    .Length = 0};

static const NCM_CtrlTxInfo LinkUp[2] = {
    {.buffer = &nwSpeedChange,
     .length = sizeof(nwSpeedChange),
     .next = &LinkUp[1]},
    {.buffer = &nwConnected,
     .length = sizeof(nwConnected),
     .next = 0}};

static const NCM_CtrlTxInfo LinkDown = {
    .buffer = &nwDisconnected,
    .length = sizeof(nwDisconnected),
    .next = 0};

static NCM_CtrlTxInfo *nextTransmission = {0};
```

The next step is some configuration in the `usb_config.c`. We need to map the TxCallback of the Control Endpoint as well as the Class-Reset in case the selected alternate interface id changes.

```C
void USB_ConfigureEndpoints() {
    // Configure all endpoints and route their reception to the functions that need them
    USB_CONFIG_EP IntEP = {
        .EP = 1,
        .RxBufferSize = 16,
        .TxBufferSize = 16,
        .TxCallback = NCM_ControlTransmit,
        .Type = USB_EP_INTERRUPT};

    USB_SetEPConfig(IntEP);
}

void USB_ResetClass(char interface, char alternateId) {
    NCM_Reset(interface, alternateId);
}
```

The last step is to put it all together and send the control messages in `ncm_device.c`:

```C
static void NCM_ControlTransmission() {
    if (nextTransmission != 0) {
        USB_Transmit(1, nextTransmission->buffer, nextTransmission->length);
        nextTransmission = nextTransmission->next;
    }
}

void NCM_Reset(char interface, char alternateId) {
    if (interface == 1) {
        if (alternateId == 1) {
            NCM_LinkUp();
        } else if (alternateId == 0) {
            // Reset Network
            nextTransmission = 0;
        }
    }
}

void NCM_LinkUp() {
    nextTransmission = &LinkUp[0];
    NCM_ControlTransmission();
}

void NCM_LinkDown() {
    nextTransmission = &LinkDown;
    NCM_ControlTransmission();
}

void NCM_ControlTransmit(char ep, short length) {
    NCM_ControlTransmission();
}

```