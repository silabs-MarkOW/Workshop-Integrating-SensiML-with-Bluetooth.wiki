# Silicon Labs Workshop - Integrating SensiML with Bluetooth Low Energy

## Information Flow
![Block diagram of information flow from microphone to mobile app](slides/block1.svg)

In this workshop we will explore how to integrate a SensiML Knowledge
Pack, the corresponding sensor data collection and Silicon Labs
Bluetooth stack which will allow us to leverage the power of machine
learning, enhanced with the MVP present on the EFR32xG24, to draw
inferences from a high bandwidth signal, reducing the information flow
to a low bandwidth stream of Bluetooth Low Energy notifications sent
to a mobile device.  This slide illustrates this process, based upon
the [SensiML Guitar
Tuning](https://github.com/sensiml/SensiML_xG24_Microphone_Recognition)
example.  The approximately 1 bit-per-second flow after the Knowledge
Pack may of course vary by orders of magnitude up or down depending
upon the signal, but is representative on signals similar to the
original training data.

## GSDK 4 with Bluetooth Low Energy in an SoC configuration
![Overview of GSDK 4 with Bluetooth in SoC](slides/block3.svg)

This slide illustrates the control flow in an Bluetooth SoC example
project.  To clarify why we call it an SoC configuration, this is to
differentiate it from an RTOS configuration where the Bluetooth stack
is integrated with a Real-Time Operating System such as Micrium or
FreeRTOS, or an NCP configuration where the Bluetooth stack is running
as a Network CoProcessor handling all the low level activity while
application level data is communicated to a Host application on a
separate processor via UART.  Coming out of Reset, the system level
initialization is called, then the first function we will populate,
app_init().  Control then passes into an infinite loop where pending
events from the stack are delivered to the application event handler,
then the second function which we will populate, app_process_action().
Finally all pending events and interrupts having been processed, the
device can go to sleep in as low an energy state as permitted, by
default this would be EM2, but in this application, during active data
collection will be EM1.  Since Bluetooth Low Energy is characterized
by sequences of precisely timed short radio events, the stack will
schedule an interrupt to wake the device with just enough time to
setup the next scheduled radio event.  The stack effectively runs in
the background through interrupt handlers.  In the case where an RTOS
is integrated, the Bluetooth stack requires three tasks, with
inter-task message queues, but for this workshop, the simple infinite
loop implementation is sufficient.  Finally, just to note that in the
NCP case, it is really just an SoC implementation where the
application relays incoming commands on UART RX to the stack and
relays command responses and events from the stack to UART TX.

## Overview of Implementation
![Detail of data flow in the implementation](slides/block2.svg)

We will collect data from the EFR32xG24 Dev Kit microphone using the
I2S Microphone driver in streaming mode.  Data is streamed from the
microphone using LDMA configured for ping-pong operation.  Each time a
buffer is filled, a callback from the driver is generated.  This
callback is in the interrupt context, so we will just copy the new
data into a FIFO.  We will pick up the data on the next call to
app_process_action, where the data is streamed into the Knowledge Pack
model, sample by sample.  If the Knowledge Pack reports a valid
inference draw from the preceding stream of samples, we will generate
a Bluetooth notification and reset the Knowledge Pack model.

# Bluetooth LE - Client - Server
![Bluetooth as client-server](slides/client-server.svg)

As a simple overview, we can consider Bluetooth LE as an example of a
client-server model, where the server provides access to a GATT
database stored on the server.  The GATT database will be covered on
the next slide.  The client can read a value from the GATT database,
or write a new value, with or without acknowledgement, completely
handled by Silicon Labs Bluetooth stack, with no application level
action required.  There is also a mechanism where the server can
deliver values to the client spontaneously as unacknowledged
notifications, or as acknowledged indications.  Notifications and
indications are generated at the application level.  We often describe
notifications as being used to signal that value has changed, but the
stack does not automatically generate these signals in response to a
write.  A stack handled write will generate an event which the
application could act upon or ignore.  It is also possible to
configure the database so that client reads and writes are handled by
the application without the values being stored in the GATT database.
For all this to be possible, the client and server must be connected,
which we will cover shortly.

# GATT - Generic Attribute
![Health Thermometer Profile](slides/gatt.svg)

GATT has a nested hierarchy.  A Profile is defined by Bluetooth SIG as
a collection of defined Services combined with some operational
requirements, such as interval and duration of fast advertising or
advertising content.  A representation of the Bluetooth Health
Thermometer Profile is illustrated in this slide.  For a device to be
qualified by the SIG as implementing this profile it must expose to
clients both the Health Thermometer Service and the Device Information
Service.  In turn each of these services must contain certain
mandatory Characteristics and may contain certain optional
Characteristics.  Each of these Characteristics shall comply with the
specified permissions and values shall be structured according to
Characteristic specification.  The value associated with a
characteristic correspond to the data flow, labeled "Value," in the
preceding slide.  Each Characteristic may contain certain descriptors.
Descriptors provide additional information about a Characteristic.
Each service, Characteristic and descriptor is identified by a UUID.
This UUID uniquely specifies the definition of the attribute, there
may be multiple instances of a given UUID in a GATT database.  In the
case where a service contains multiple Characteristics sharing the
same UUID, the contained descriptors can provide context.  For
Characteristics which have Notify or Indicate properties, a Client
Characteristic Configuration descriptor, or CCCD, is required.  The
CCCD has UUID 0x2902.  In the illustration, the Temperature
Measurement Characteristic contains a CCCD, as required, since the
Characteristic has the Indicate permission.  A client requests that a
server send indications or notifications for a given Characteristic
with the appropriate permissions, by writing to the CCCD contained in
the Characteristic.  A value of 1 would enable notifications, 2
indications and 0 disables the request.

In addition to the SIG defined services and Characteristics, it is
allowed to define custom services and Characteristics.  While SIG
defined UUIDs are generally 16-bit, custom attribute UUIDs are
128-bit.  It is possible to obtain 16-bit UUIDs from the Bluetooth SIG
in order to specify an well befined interface for third party
developers.  For the purpose of sending inferences from the SensiML
Knowledge Pack, we will define a custom service containing a custom
Characteristic with the Notify permission set.

# GATT Discovery


You may have observed that the slide showing various GATT operations
showed the client performing operations with handles.  With very few
exceptions, almost all GATT operations require handles.  There is a
process called discovery where the client can get a listing of all
service, Characteristic and descriptor UUID's with permissions and
corresponding handle.  Since the client we are using is EFR Connect,
we need not dwell on the details of how a client performs discovery.
On the server side we will also use handles.  We will define the GATT
database at build, thus we can define a name for a given
Characteristic in the configurator which will become a preprocessor
define mapping the name to handle value.

# Connection
![Connection sequences for peripheral and central](slides/connection.svg)

A peripheral is the name given to a device which sends out connectable
advertisements.  A central is a device which listens for connectable
advertisements and initiates connection, setting the connection
parameters.  This slide shows rough pseudo code for a simple
peripheral and central.  Connectable advertising is a process of
transmitting advertisement packet which contains information allowing
a central to decide if it wants to connect.  In the previously shown
Health Thermometer profile, the peripheral would include a list of
available services in the advertising packet.  Since an advertising
packet may contain up to 31 bytes, it is also possible for a central
to request an additional "scan response" packet containing an
additional 31 bytes.  After each TX, the peripheral listens for a
response which would be a scan request, or a connection request.  If
it is a scan request, the scan response is returned.  If it is a
connection request, the packet will contain the connection parameters
from the central.  The peripheral will then stop advertising and start
listening for the first packet in the connection as described in the
connection parameters.  We will implement a peripheral device.
Fortunately, the stack will take care of all the details, we just need
to start advertising and wait for a connection event.  For a central
to establish a connection, it is slightly more work.  It is necessary
to filter through a potentially large number of advertisements,
decoding the packet to find a device of interest.  It appears that the
operation could be optimized by combining the **SCAN** state and the
**CONNECT** state.  However, this is generally not the case because
the connection request must be sent 150 us after the end of the
received advertisement, but determining if the advertisement is
interesting is generally done in application space.

# Bootloader
![Commander screen shots](slides/bootloader.png)

Since is likely that many workshop attendees will switch between
running non-Bluetooth SensiML applications for data collection and
recognition the following information will be useful.  The SensiML
applications are based on the "Platform - Blink bare-metal" which does
not require a bootloader, in fact it shares the same starting address
as the bootloader in main flash.  When flashing a "bare-metal"
application, the bootloader will be overwritten, therefore when
switching from "bare-metal" to Bluetooth application, it will be
necessary to reflash the bootloader.  The Bluetooth application starts
after the end of the bootloader, so flashing it does not affect the
bootloader.

# Generating Knowledge Pack

![KP Download](slides/download.png)

You will download your Knowledge Pack from the [SensiML Analytics Toolkit](https://sensiml.com/plans/community-edition/)

Be sure to verify the "HW Platform" is the "Silicon Labs xG24 Dev Kit"
(1) and that the "Format" is set to "Library" (2).  Just verify that
the "Hardware Accellerator" is set to "Silicon Labs MVP AI Accelerator".

# Bluetooth Events of Interest

Recalling that events are delivered from the Bluetooth stack to sl_bt_on_event(evt), the following events will be handled:
* [sl_bt_system_boot](https://docs.silabs.com/bluetooth/3.3/a00032) -- this event indicates that the Bluetooth stack is initialized and ready to receive commands.  We will start advertising using [sl_bt_legacy_advertiser_start()](https://docs.silabs.com/bluetooth/3.3/a00043#gafbe2b47ed2e88b2c96ef028e1df388d3) which will generate a default advertising packet including the device name pulled from in the GATT database Characteristic, "Device Name", in the Generic Access service.
* [sl_bt_evt_connection_opened](https://docs.silabs.com/bluetooth/3.3/a00056) -- this event indicates the a central has sent a connection request and the devices are now connected.  This event will include the connection handle which will be required to send notifications.
* [sl_bt_evt_gatt_server_characteristic_status](https://docs.silabs.com/bluetooth/3.3/a00083) -- this event has two purposes, reporting that the client has acknowledged an indication, or reporting that the client has written to the Client Characteristic Configuration descriptor which generally indicates a request to enable or disable notification or indication.  We will enable or disable data connection, analysis and notification of inferences accordingly.
* [sl_bt_evt_connection_closed](https://docs.silabs.com/bluetooth/3.3/a00063) -- indicates connection has closed.  If data collection and processing are active they should be halted.  Advertising will be restarted.

# I2S Microphone Driver

The following functions from the I2S Microphone Driver are used:
* [sl_mic_init(uint32_t sample_rate, uint8_t channels)](https://docs.silabs.com/gecko-platform/4.0/hardware-driver/api/group-mic#ga9aa3bd76e231fbb07881f0624c70f9f0)
* [sl_mic_start_streaming(void *buffer, uint32_t n_frames, sl_mic_buffer_ready_callback_t callback)](https://docs.silabs.com/gecko-platform/4.0/hardware-driver/api/group-mic#ga8af3c88d412442d8d6f6de3f6b8267a1) --- will be used as a ping-pong buffer, echo of length n_frames, so sizeof(buffer) >= channels * n_frames * sizeof(int16_t)
* [sl_mic_stop (void)](https://docs.silabs.com/gecko-platform/4.0/hardware-driver/api/group-mic#ga61629107c3fcb1ef74cfce4be05c1617) --- used to halt data collection, analysis and notification when halting notifications requested by client, or connection loss.

# Knowledge Pack API calls

The following API calls are used:
* `void kb_model_init()` --- Initialize the parameters of all the models, this function must be run before calling any other functions in the knowledge pack. 
* `int kb_reset_model(int model_index)` --- Advance the model so it is ready for new sample data. Call this after very classification event is received prior to passing in more data.
* `int kb_run_model(SENSOR_DATA_T *pSample, int nsensors, int model_index)` --- Stream single sample of data into model pipeline.  This is the main entry point into the pipeline. It is designed to work on streaming data and takes a single timepoint of data as an array as input.

Additional comments are found at [Calling Knowledge Pack APIs from your code](https://sensiml.com/documentation/knowledge-packs/building-a-knowledge-pack-library.html#calling-knowledge-pack-apis-from-your-code)