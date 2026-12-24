![CoolProp Logo](https://raw.githubusercontent.com/henningjp/WikiImages/master/CoolProp.png)
# Welcome to the CoolProp Wiki!  

This is the CoolProp main repository for active development.  If you wish to contribute, please fork from this repository and make pull from your own fork.  The purpose of these wiki pages is to provide guidance on contributing using git and Github and to help new contributors understand how the process works.

# About
[CoolProp](https://www.coolprop.org) is a C++ library that implements:  
* Pure and pseudo-pure fluid equations of state and transport properties for over 130 components
* Mixture properties using high-accuracy Helmholtz energy formulations
* Correlations of properties of incompressible fluids and brines
* Computationally efficient tabular interpolation with SVD+SBTL or bicubic/TTSE
* Highest accuracy psychrometric routines
* User-friendly interface around the full capabilities of NIST REFPROP
* Fast IAPWS-IF97 (Industrial Formulation) for Water/Steam
* Cubic equations of state (SRK, PR)
* PC-SAFT equation of state
* Strict GERG-2004 / GERG-2008 equations of state for natural gases

# Contributing

Contributions to the CoolProp project are welcomed and encouraged!  Become a Contributor and help us make CoolProp better! There is always a need for:
* Bug fixes and patches
* Code enhancements
* New features
* New CoolProp wrappers
* New material properties

# Development Guidance 

* [[Contributing: git development workflow|Contributing:-git-development-workflow]]  
* [[Collaborating: git development workflow|Collaborating:-git-development-workflow]]  
* [Information for Developers](https://www.coolprop.org/develop/index.html) of [**CoolProp**](https://www.coolprop.org)  
* [[Coding Guidelines]]

# Design Proposals

* [[Multiphase equilibrium API proposal|Multiphase-equilibrium-API-proposal]]: a proposed interface for any number of phases, compared with other libraries; comments wanted

# Performance Notes

* [[Mixture PT flash in CoolProp 8.1|Mixture-PT-flash-in-CoolProp-8.1]]: what changed since 8.0, and a comparison with REFPROP

# Frequently Asked Questions  

Please see the [FAQ file](https://github.com/CoolProp/CoolProp/blob/master/FAQ.md) in the main repository.
