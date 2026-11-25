.. FM_Receiver documentation master file, created by
   sphinx-quickstart on Sat Mar 23 13:02:50 2019.
   You can adapt this file completely to your liking, but it should at least
   contain the root `toctree` directive.

Project: Binary Neural Network (BNN) 
=========================

1) Introduction
---------------

In this project, we develop a binary neural network for MNIST digit classification. Binary neural networks use only -1s or 1s for model weights and activations.
The main goal of this project is to implement a binary neural network using XNOR and popcount operators instead of multiplication and summation and optimize the design.  



2) Materials
------------
The starter files for the project can be found at `bnn_project <https://github.com/KastnerRG/Read_the_docs/tree/master/project_files/project5_bnn>`_.

The bnn_project folder contains:

* python folder: Python example implementation

  - dataset

  - weights

  - bnn_mnist.py - This is example code that implements a BNN in Python and is useful for understanding how a BNN works. Run it from the ``python`` folder.

* hls folder:

  - bnn.cpp - The place where you write your BNN code. Currently, it only contains helper functions to help you unpack the input samples and model weights.

  - bnn.h - header file

  - bnn_test.cpp - incomplete testbench for each layer and final output

  - Makefile, __hls_config__.ini, directives.tcl - Use these to build your project for either board (see below)

  - script.tcl - Legacy Vitis HLS 2022.2 script; PYNQ-Z2 only

* README.md

Target Board:

* PYNQ-Z2: ``xc7z020clg400-1``
* AUP-ZU3: ``xczu3eg-sfvc784-2-e``

Software: Vitis HLS 2024.1 (the Makefile uses the Vitis Unified ``vitis-run`` flow)

Clock Period: 10 ns or 100MHz

Run ``make`` from the ``hls`` folder. ``TARGET`` selects the board; the two boards use separate output folders:

.. list-table::
   :header-rows: 1
   :widths: 30 35 35

   * - Step
     - PYNQ-Z2
     - AUP-ZU3
   * - HLS synthesis and report
     - ``make report``
     - ``make report TARGET=zu3``
   * - Bitstream and HWH
     - ``make bitstream``
     - ``make bitstream TARGET=zu3``
   * - HLS component
     - ``bnn.comp``
     - ``bnn_zu3.comp``
   * - Overlay files
     - ``build/pynq/bnn.bit``, ``build/pynq/bnn.hwh``
     - ``build/zu3/bnn.bit``, ``build/zu3/bnn.hwh``

``make test`` compiles and runs ``bnn_test.cpp`` and is the same for both boards.
See :doc:`ZU3-example` (section 5) for build options and the AUP-ZU3 board setup.



3) Design Instructions
----------------------
The Python code provides a functionally correct implementation of the BNN.  The ``feed_forward_quantized`` function takes as input an MNIST image, executes the BNN, and outputs the classified result (a digit between 0 and 9). 

The function that you must replicate in HLS is:	

.. code-block :: python3

	def feed_forward_quantized(self, input):
	"""
	This function does BNN
    	:param input: MNIST sample input
    	:return:
    	"""

    	# layer 1
    	X0_input = self.quantize(self.sign(self.adj(input)))
    	layer1_output = self.matmul_xnor(X0_input, self.fc1w_qntz.T)
    	layer1_activations = (layer1_output * 2 - 784)

    	# layer 2
    	layer2_input = self.sign(layer1_activations)
    	layer2_quantized = self.quantize(layer2_input)
    	layer2_output = self.matmul_xnor(layer2_quantized, self.fc2w_qntz.T)
    	layer2_activations = (layer2_output * 2 - 128)

    	# layer 3
    	layer3_input = self.sign(layer2_activations)
    	layer3_quantized = self.quantize(layer3_input)
    	layer3_output = self.matmul_xnor(layer3_quantized, self.fc3w_qntz.T)
	final_output = (layer3_output * 2 - 64)
	
	A = np.array([final_output], np.int32)
	return A


.. code-block :: python3

	# Executing the Python file will run 10000 MNIST images, each of size 28*28=784, and return a classification. The accuracy is the percentage of correct classifications. 
	Running BNN which uses XNOR
	The shape of the input: (10000, 784)
	Accuracy: 89.39

	

4) Project Tasks
------------
You are provided with an incomplete C++ testbench and a complete Python golden model. Your project involves building a good testbench that works with Python (50%), and implementing the design and optimizing it (50%).

1. Read and understand the Python code. Add functionality to the Python code to generate a C++ header file named ``hls/golden.h`` with inputs, weights, and golden outputs as C++ int arrays. Hint: first layer takes 784 weights, one per 28x28 inputs. Since 784 is not divisible by 32, padding is required if it is to be stored as an int32 array. You may store it as an int16 array without padding, which is more elegant. 
2. Update the C++ testbench with ``#include golden.h``, such that it compares the outputs of every stage of hardware with python-generated golden values from your header. Update ``bnn.cpp`` to use the weights from the header.
3. Design and implement a functionally correct ``feed_forward_quantized`` function for a binary neural network in HLS. Make sure to use XNOR and popcount operations. Use the testbench you developed to test your design along the way, checking the output of each layer of your network. Your HLS design must match the golden outputs given in the testbench. Hint: Remember to (1) do the XNOR only on valid bits (not padding), and (2) adjust for the difference due to (-1,1) binary from training in Python and (1,0) binary used in hardware.
4. Optimize your design to increase throughput and minimize latency. Consider optimizations like dataflow, loop unrolling, and pipelining. Provide details and trade-offs of design optimizations in your report.
5. Demo the project on your board (PYNQ-Z2 or AUP-ZU3). This project does not provide an example Jupyter notebook so you should create a notebook that demos your result. If ``bnn`` uses ``m_axi`` ports, the Makefile keeps the HLS default of 64-bit buffer addresses on both boards. Each pointer then has two registers: the low word at its offset and the high word at offset + 4. Read the offsets from the generated register map (``print(ol.bnn_0.register_map)``) instead of hard-coding them.

   - PYNQ-Z2: write ``buffer.physical_address`` to the low register. The high register stays 0. (If you build in the GUI and disable ``m_axi_addr64`` as in :doc:`axi4`, there is no high register.)
   - AUP-ZU3: write both halves, ``address & 0xFFFFFFFF`` to the low register and ``address >> 32`` to the high register. Do not disable ``m_axi_addr64``.

6. Provide a report that: (1) documents your testbench integration (2) explains your different optimizations, (3) describes how you decided to interface your HLS IP core, and (4) provides details regarding your notebook demo. 

Note: You can change the interface of the top-level HLS code. If you do, you should explain the rationale for these changes in your report. 

Grading:

* 45% for the implementation and documentation of a testbench integrated well with Python code. 5% for extra effort in making your code elegant, concise (fewer lines) and readable, relative to other groups.
* 45% for implementing the hardware design and applying optimizations. 5% extra for further creative optimizations, relative to other groups.

All projects will be ranked based on the two criteria above. The extra 10% is intentionally left subjective. We cannot tell you what steps you can take to get it. It is an exercise for your creativity.

You must invite the TA for this project (GitHub username: abarajithan11) to your repo and make sure he has access. If he does not have access to the repo a day after the deadline, for ANY reason, you will be deducted 10 points from the total.

5) Optimization Hints
-----------------------
* The inputs and weights are packed into 32-bit values to ease the transfer of data. The weights are padded when necessary so that the weights corresponding to neuron are aligned at 32-bit boundaries. The Python code has all the functions used for this packing.

* You are free to treat the intermediate values however you wish. You can keep them as 32-bit values, typecast them into 32 1-bit values, or ... 

* Here are some `popcount implementations <https://nimrod.blog/posts/algorithms-behind-popcount/>`_. Note that these target processor implementations and might not be translate well into hardware, but they should provide some insight.

6) Submission Procedure
-----------------------

You have to submit your code (and only your code, not other files nor HLS project files). Your code should have everything in it so we can synthesize it directly. 
This means that you should use pragmas in your code, and not use the GUI to insert optimization directives. We must be able to import your source file and directly synthesize it.

You must follow the file structure below. We use automated scripts to pull your data, so **DOUBLE CHECK** your file/folder names to ensure they correspond to the instructions.

Your repo must contain a folder named "bnn_project" at the top level. This folder must be organized as follows (similar to previous projects):

**Contents:**

* **Report.pdf**

* Folder **bnn_project**

  - Source code for design and testbench (``*.py``, ``*.cpp``, ``*.h``, ``*.tcl``) and reports (``.rpt`` and ``.xml``).

* Folder **Demo**

  - ``.bit`` and ``.hwh`` files, from the same build for the board you demo on (``build/pynq/`` or ``build/zu3/``)
  - ``bnn.ipynb`` host file. State in it which board (PYNQ-Z2 or AUP-ZU3) it targets.

**Report:** For this project, you must submit a report describing your testbench integration and your design's implementation. You may add figures, diagrams, tables, or charts to describe your 
architectures with a short paragraph explaining them. There are no specific questions to answer. Just explain your design. 
We will check if (1) your final BNN project functions are functionally correct (they pass their test benches) and (2) they use XNOR and popcount operations. 
