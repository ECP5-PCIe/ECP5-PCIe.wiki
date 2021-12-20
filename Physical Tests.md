# Physical Tests

The tests are located in the Tests folder.

## `test_pcie_phy.py`
This initializes a `LatticeECP5PCIePhy` and records some symbols which are sent over the link.

`python test_pcie_phy.py run` compiles and uploads it while `python test_pcie_phy.py grab` gets the data from the buffer and prints it. Additionally there is `python test_pcie_phy.py speed` which compiles it for a LFE5UM-25F and then you can read in the compile report how many MHz it gets and how much of the device it occupies.

## `test_pcie_ltssm.py`
This does about the same but without using the `LatticeECP5PCIePhy` class. It has more extensive debug capabilities which you can configure by changing the variables at the top of the file, for example setting `STATE_TEST` to true waits until the LTSSM is in the `TESTING_STATE` and then starts recording.

Sometimes `python test_pcie_phy.py grab` displays nothing, in these cases you need to execute `pci enum` on the ROCKPro64 quickly after executing `python test_pcie_phy.py grab` (I think before the serial timeouts?), then it works.