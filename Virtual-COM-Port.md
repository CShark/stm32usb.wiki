A CDC device consists of two interfaces and two endpoints. One endpoint is used for device management (setting the baud-rate, parity, stop bits, flow control, reporting changes of the serial line, etc.) and the other is used for the actual data.

The documentation for the definition is found in the [CDC120 and PSTN120 documents](https://www.usb.org/document-library/class-definitions-communication-devices-12) from the USBorg. They are pretty readable at only ~30 pages each.

## Device Descriptor / IAD
The device needs to mark itself as a CDC device, define which kind of control is required (modem, telephone, serial, ethernet, etc.) and depending on the control type also the version of the control sequences. Serial devices use the ACM (Abstract Control Model) for device management.

| Field | Value | Meaning |
| - | - | - |
| Class | 0x02 | Communication Device Class |
| SubClass | 0x00 | Refer to interface for value |
| Protocol | 0x00 | Refer to interface for value |

## Interfaces
We need to define two interfaces. One will contain the CDC-Definition with the management endpoint while the other will contain the data endpoint. The Control Interface will contain quite a bit of metadata to bundle everything together.

### Control Interface
| Field | Value | Meaning |
| - | - | - |
| Class | 0x02 | CDC |
| SubClass | 0x02 | Use ACM |
| Protocol | 0x01 | Use V.250 commands for ACM |

### Functional Descriptors
The control interface will include functional descriptors before the endpoint descriptors to define how the CDC-Device behaves, which features are supported and which interfaces belong to this function.

#### Header Functional Descriptor
Source: CDC120, Table 15 \
This descriptor starts the list of function descriptors.

| Field | Size | Value | Meaning |
| - | - | - | - |
| Length | 1 | 5 | Length of the Header descriptor |
| Descriptor Type | 1 | 0x24 | This descriptor belongs to an interface descriptor |
| Descriptor Subtype | 1 | 0x00 | This is a header descriptor |
| CDC-Version | 2 | 0x0110 | Version 1.1 of the CDC definition |

#### ACM Descriptor
Source: PSTN120, Table 4 \
This descriptor defines which control capabilities this CDC-Device supports (Network, Break, Flow control, Device specific communication). A Virtual COM Port only needs to support the Line Coding and Serial/Control line state.

| Field | Size | Value | Meaning |
| - | - | - | - |
| Length | 1 | 4 | |
| Descriptor Type | 1 | 0x24 | The descriptor belongs to an interface |
| Descriptor SubType | 1 | 0x02 | This is an ACM descriptor |
| Capabilities | 1 | 0x02 | Which capabilities this ACM descriptor supports; 0x02 for COM ports |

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

#### Endpoints
The Control Interface needs one Notification Interrupt IN-Endpoint when used with ATM to report changes in the serial connection (for virtual ports those don't have to be implemented).

### Data Interface
| Field | Value | Meaning |
| - | - | - |
| Class | 0x0A | Data Interface Class |
| SubClass | 0x00 | Unused |
| Protocol | 0x00 | No class specific protocol required |

#### Endpoints
The Data Interface needs an IN- and an OUT-Endpoint of type Bulk or Isochronous. Interrupt-endpoints are not supported.