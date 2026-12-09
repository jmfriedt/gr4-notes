# GNU Radio 4 installation notes

## Installing GNU Radio 4 and dependencies (studio)

Tested on Debian GNU/Linux sid (16 Aug. 2026)

Will not work with G++-14, make sure to install ``g++-16`` and
```
sudo apt install libboost-ext-ut-dev
```

Install GNU Radio 4:

```
git clone https://github.com/gnuradio/gnuradio4
cd gnuradio4
export ELECTRON_GET_USE_PROXY=1
export GLOBAL_AGENT_HTTPS_PROXY=http://proxy:port   # tune to your setting if using a proxy
cmake --preset full
cmake --build --preset full
source build/full/activate.sh
```

Execute REST server:
```
./install/full/bin/gr4cp_server
```
results in
```
Using GNU Radio 4-backed block catalog
Using GNU Radio 4-backed scheduler catalog
Listening on 0.0.0.0:8080
```

Launch user interface (requires a lot of NPM packages):
```
cd src/gnuradio4-studio
npm run dev
```
results in
```
  VITE v6.4.1  ready in 922 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: http://192.168.1.50:5173/
  ➜  Network: http://192.168.4.12:5173/
  ➜  press h + enter to show help
```

Connect the web browser to server:5173 to use GR4-studio

## Custom OOT

Install the package template generator
```
git clone https://github.com/TheWylieStCoyote/gr4_modtool
cd gr4_modtool
pip install -e "."
cd
gr4_modtool newmod --name jmftest  # Y to prepend gr4_ and all others
cd gr4_jmftest
```
I have to edit ``CMakePresets.json`` and replace ``g++-14`` with ``g++-16``.
```
cmake --preset default && cmake --build --preset default
gr4_modtool newblock --template sync # SquareTest and accept all
```
edit ``blocks/include/gnuradio-4.0/SquareTest.hpp`` and
```
    [[nodiscard]] constexpr T processOne(T in) const noexcept {
        return in * in;
```
then compile with
```
gr4_modtool build
```
In case of failure, make sure ``source gnuradio4/build/release/activate.sh`` was
applied on this terminal. After some time...
```
[1/3] Building CXX object blocks/test/CMakeFiles/qa_SquareTest.dir/qa_SquareTest.cpp.o
[2/3] Linking CXX executable blocks/test/qa_SquareTest
```
