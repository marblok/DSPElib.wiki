**Welcome to Wiki pages of the Digital Signal Processing Engine library (DSPElib)**

The DSPElib is a C++ library for rapid multirate digital signal processing (DSP) standalone applications development.
The library provides extensive support for standalone DSP applications implementation and debugging. 
It has been prepared mainly for use with an open gcc compiler in Windows (with MinGW) and Linux. 
Recent library versions provide the initial implementation of audio input and output blocks also for Linux based on ALSA library.
Nevertheless, the library is also compatible with Microsoft Visual Studio and its compiler.

This is the clone of the project https://git.pg.edu.pl/dspe/DSPElib where it was previously hosted. 

The main idea of the library is that DSP algorithm blocks correspond directly to C++ objects
which allows the DSP algorithm to be implemented based on their block diagrams in a simplified manner.
The algorithm is implemented by clocks' definitions, objects' (processing blocks) creation, and the definition of connections between particular inputs and outputs.

- [Basic code example](#basic-code-example)
- [Features](#features)
- [More details](#more-details)

(<tiny><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></tiny>)

## Basic code example
~~~C++
int main(void)
{
  long int Fp;
  DSP::Clock_ptr MasterClock;
  
  // mater clock declaration
  MasterClock = DSP::Clock::CreateMasterClock(); 

  // DSP blocks creation
  DSP::u::WaveInput AudioIn(MasterClock, "test.wav", ".");
  Fp = AudioIn.GetSamplingRate();
  DSP::u::AudioOutput AudioOut(Fp);

  // connection definition
  AudioIn.Output("out") >> AudioOut.Input("in"));

  // processing loop
  do {
    DSP::Clock::Execute(MasterClock, Fp/8);
  }  while (AudioIn.GetBytesRead() != 0);

  // final cleanup
  DSP::Clock::FreeClocks();
  return 0;
}
~~~

## Features

-	Support for DSP multirate algorithms with feedback loops (sample by sample processing: non-block processing)
-	Simplified DSP algorithms implementation
	- implementation with direct relation to algorithm’s block scheme with simple code syntax
-	Simplified DSP algorithm modification
	- algorithms can be readily redesigned - new blocks introduction or blocks replacement with blocks connections reorganization is extremely simple
	- high backward compatibility: library kernel modifications (performance improvements or bugs eliminations) do not require application code modification
-	DSP algorithms debugging
	- signals at any point of the implemented algorithm can be readily accessed
	- extended logging: e.g. reporting problems with algorithm structure or clocks mismatch; problems reporting with the use of standard or user-defined block names
	- runtime algorithm block scheme generation (based on actual implementation)
-	Simplified creation of library extensions (at different library levels)
	- macro objects (representing groups of DSP blocks with their connections)
	- special blocks with used defined callbacks
	- new DSPE library blocks (C++ classes) – all basic DSP blocks management mechanisms are preimplemented


## More details

- [Library documentation page](DSPElib-documentation)
- [Library presentation (in English)](docs/DSPE_leaflet_04_2010_v_2023.pdf)
- [Library presentation (in Polish)](docs/DSPElib%20prezentacja%202023_11_10.pdf)
- [Notes on library use with Visual Studio Code](VSCode-DSPElib-readme) - Windows Msys2 MinGW and Linux (including WLS2)
- [Notes on library use with Visual Studio 2019](VS2019-DSPElib-readme)