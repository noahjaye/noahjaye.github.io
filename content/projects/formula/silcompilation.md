+++
date = '2026-11-10T02:30:21-05:00'
draft = false
title = 'SIL Compilation Layer'
+++

> Spoiler: this code never made it onto the car or into our systems. Read on to see why!


The SIL compilation layer is the first project that I ever worked on for McMaster Formula Electric. The basic idea was to compile our firmware, which was written to be completely platform-agnostic, to a defined Software-in-the-Loop testing platform that would interface with an existing test server, allowing for full-system software tests.

This project had 3 major bumps that I had to get over: navigating a complicated firmware architecture, defining a protobuf interface for the first time, and writing a runtime that would talk to a server over sockets. A bonus fourth was balancing first year engineering work and my first round of university exams, which fragmented my time and attention.

In short, this project failed because it was non-deterministic, tied to arbitrary wall-clock time, and imposed major restrictions on firmware capabilities because of architectural requirements for a platform-agnostic main app.

## Architecture
{{<img center="true" src="/images/archdoc.png" width=500px caption="Fig 1. Our embedded HAAAAL (HA^4L)">}}

At McMaster Formula Electric, we run 4 main boards, which all use CAN (Controller Area Network, a shared serial bus for microcontrollers), digital GPIO, and analog input signals. 3 of our boards run identical chips. A major goal of the team is to run full-system SIL tests, which means compiling logically identical software for a virtual machine with exposed sockets instead of physical registers. 

There are a ton of ways to abstract this system. When I joined, we had a 4-part abstraction system which separated code on platform specificity and project specificity. Application code was written to be platform independent and project specific, which nicely took care of the logically identical SIL requirement. 

To introduce platform specifics for a project, such as the SIL runtime or hardware vs software timers, you'd use the `bindings.cc` file, which pulled in platform-specific project-specific code, including specific peripherals. Bindings referenced the MCAL (MicroController Abstraction Layer), which gave the implementations of peripheral types for boards, and MCAL pulled the interfaces for those peripherals from our final layer, `periph`.

As an example, consider an analog input, such as the `suspension_travel3` signal measured by the Low Voltage controller on real hardware. This peripheral is declared in `racecar/projects/lvcontroller/src/platforms/stm32-ev6/bindings.cc`:
```
namespace mcal {
using namespace mcal::stm32f;
//...
AnalogInput suspension_travel3{&hadc1, ADC_CHANNEL_15};
//...
}
```
and then again, as 
```
namespace bindings {
using namespace macfe::periph;
//...
AnalogInput& suspension_travel3 = mcal::suspension_travel3;
//...
}
```

Now, consider `racecar/projects/lvcontroller/src/platforms/sil/bindings.cc`:
```
namespace mcal {
using namespace mcal::sil;
//...
AnalogInput suspension_travel3{&inputs.suspension_travel3};
//...
}
```
and then again, as 
```
namespace bindings {
using namespace macfe::periph;
//...
AnalogInput& suspension_travel3 = mcal::suspension_travel3;
//...
}
```

This allows each `bindings.cc` file to specify MCAL, using the high-level peripheral definition of a peripheral to bring that MCAL into a specific project. Notably, bindings remains the same per project.

This system is very elegant, since it lets you define platforms in your bindings and MCAL, and then by flipping a build flag, you can compile all of your firmware to that system.

## Making Changes
While elegant, this architecture is also very complicated. Knowing where to make a change, what needed to change upstream, and what to change about all other projects to align them presented quite the challenge. 

I decided to write my runtime compilation target in a new bindings.cc file for the Low Voltage controller project, since it was a new platform for a specific board. This also required defining a new MCAL for SIL, which defined stripped-down CLI versions of most of our peripherals.

The problem of alignment encourages poor short-term architectural decisions. I was incorrect for writing the runtime in bindings.cc, and I knew it at the time. However, writing it in MCAL would have required that I define a suitable compilation target for every other board to pass CI, which I did not want to do in favor of getting it working once and then exporting it afterwards.

Alignment also disallows certain hardware-specific features from being used if they cannot be well-implemented on all platforms. The most significant for our team was the loss of interrupts as a usable feature. There was no obvious stand-in for interrupts at the SIL level given how it had been planned, and so the app simply didn't use them.  

## Protobuf
After spending a chunk of time deciding where to put the project, I set about learning protobuf. On its face, protobuf is not terribly complex. At the time, though, I had absolutely no idea how to read language/tool documentation for systems-level things, and I got way too hung up on protobuf vs nanopb vs cap'n proto vs just writing my own scheme.

I ended up going with nanopb, as it was the easiest to implement, and seemed to provide all of the necessary functionality.

## COBS Sidebar
This is an implementation detail of the runtime, but I want to give a shoutout to Consistent Overhead Byte Stuffing. I think it's really cool, and got me interested in communications algorithms. Before using COBS, I delimited all messages with two zeros, since the protobuf scheme happened to guarantee that there would be maximally one zero in a row per message. This is a little bit inefficient, at least compared to COBS, and it didn't seem robust.

COBS takes care of this by prepending a byte that contains the distance to the first zero byte, and replacing all subsequent zero bytes with the distance either to the next zero byte or the end. The disadvantage here is that the first byte needs to be able to "supervise" every byte in the packet, or else the first occurrence of a zero could occur past what the first byte can count. To get around this, COBS adds a sort of repeater byte for the first byte to point to in such a scenario. This is the consistent overhead in the protocol's name: at most, you need \(\left\lceil{\frac{n}{254}}\right\rceil\) extra bytes to send a message of \(n\) data bytes. 

## Runtime
The runtime itself was not too complicated. Basically, I set up two threads in the C program to read and write data constantly through protobuf (nanopb) as it came, with the main thread processing the data which would be sent. I even used mutexes! Learning the basics of socket programming was made harder by my continued insistence on "reading the docs", these being the opengroup specifications of sockets. The silver lining here is that now I know what `SOCK_SEQPACKET` is. Is it TCP? UDP? Yes! More precisely, it provides the connection capability of TCP (ordering, reliability) while sending the bounded messages of UDP. I went with TCP, since that's what the server used, and COBS came in to provide boundaries.

Retrospectively, this approach to SIL is prone to race conditions with threads simply running as quickly as they can, and there was no reason to try and run this test in "real time" or whatever it was approximating. A major advantage of SIL conceptually is that it can be deterministic, and since you're not testing hardware or timing, the simulation can control time. 

Changing the test server was out of scope for this project, and it was initially written to be used as a realtime hardware-in-the-loop testing system, so there was no good way to make it provide an input and wait for output before proceeding. If I were to make this project again, I would modify the server anyway, since I am now in a position to make those kinds of sweeping changes. 

To see why I didn't do that, and how we instead ended up loosening the architecture a bit in favor of a new kind of testing that allows for hardware specific features like interrupts on our main boards, [read on](../rearch).