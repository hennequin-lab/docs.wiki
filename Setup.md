# Setting up your environment
The instructions below are currently written for Mac OSX, 
though procedure should be similar in Linux.

The following procedure will install most packages inside a 
`utils` folder in the home directory.

## Installing OPAM (package manager for OCaml) and basic libraries

```sh
brew install opam
opam init
eval $(opam env)
opam switch create 4.08.1+flambda 
eval $(opam env)
opam install utop merlin  
```

## Installing the Owl Ecosystem

### Install Owl

```sh
brew install openblas
brew install plplot
cd ~
mkdir utils
cd utils
git clone https://github.com/owlbarn/owl
cd owl
opam pin .
```

### Install Owl ODE
```sh
cd ~/utils
curl -SL https://computing.llnl.gov/projects/sundials/download/sundials-3.1.1.tar.gz | tar -xf - -C .
cd sundials-3.1.1
mkdir sundials-build
cd sundials-build
cmake -Wno-dev ../../sundials-3.1.1
sudo make install
opam install sundialsml
cd ~/utils
git clone https://github.com/owlbarn/owl_ode
cd owl_ode
opam pin .
```

### Install Owl Opt

```sh
opam install lbfgs
cd ~/utils
git clone https://github.com/owlbarn/owl_opt
cd owl_opt
```

### Install Jupyter

Install jupyter notebook with python package manager `pip` or `conda`.

```sh
opam install jupyter
jupyter kernelspec install --name ocaml-jupyter ~/.opam/4.08.1+flambda/share/jupyter
```

### Install Gp and Juplot
```sh
brew install gnuplot
cd ~/utils
git clone https://github.com/hennequin-lab/gp
cd gp
opam pin .
cd ~/utils
git clone https://github.com/hennequin-lab/juplot
opam pin .
```

## Useful OCaml Resources
- [PKP Tutorial](https://github.com/pkp-neuro/pkp-tutorials)
- [Cornell CS3110](https://www.cs.cornell.edu/courses/cs3110/2019sp/textbook/intro/3110.html) 