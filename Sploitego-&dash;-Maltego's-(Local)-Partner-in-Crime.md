# 1.0 - Introduction

Sploitego is a **rapid** local transform development framework for [Maltego](http://paterva.com/) written in Python. The original focus of Sploitego was to provide a set of transforms that would aid in the execution of penetration tests, and vulnerability assessments. Ever since it's first prototype, it has become evident that the framework can be used for much more than that. Sploitego is perfect for anyone wishing to graphically represent their data in [Maltego](http://paterva.com) without the hassle of learning a whole bunch of unnecessary stuff. It has generated interest from digital forensics analysts to pen-testers, and even [psychologists](http://www.forbes.com/sites/kashmirhill/2012/07/20/using-twitter-to-help-expose-psychopaths). Sploitego's core features include:

* An easily **extensible and configurable** framework;
* A set of **powerful** and **easy-to-use** scripts for debugging, configuring, and installing transforms;
* A **plethora** of auxiliary modules focused on [Open Source Intelligence (OSINT)](http://en.wikipedia.org/wiki/Open-source_intelligence)
  gathering as well as **penetration testing**;
* Finally, a great number of **really awesome pen-testing transforms**.

## 1.1 - Terminology

Before we get started with the documentation, it might be useful to introduce some of the terminology that will be used throughout the documentation:

* **Entity**: a node on a Maltego graph that contains a piece of information (e.g. a `Person` entity contains a person's full name and other details).
* **Transform**: data mining logic that takes an entity as input and returns zero or more related entities as output.
* **Input Entity**: is the entity which Maltego passes to the transform upon execution.
* **Output Entity**: is the entity which is returned from the transform.
* **Transform Module**: a python module local transform code.
* **Transform Package**: a python package containing one or more transform modules.
