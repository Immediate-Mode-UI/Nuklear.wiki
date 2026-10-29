

Welcome to the Nuklear wiki. Here you will find links to all documentation. If you want to learn more about the available components see the sidebar, which has them all listed out. 

# Installation
Click the download button for your operating system:

<p float="left">
  <a href="https://github.com/easydiffusion/easydiffusion/releases/latest/download/Easy-Diffusion-Linux.zip"><img src="https://github.com/easydiffusion/easydiffusion/raw/main/media/download-linux.png" width="200" /></a>
  <a href="https://github.com/easydiffusion/easydiffusion/releases/latest/download/Easy-Diffusion-Mac.zip"><img src="https://github.com/easydiffusion/easydiffusion/raw/main/media/download-mac.png" width="200" /></a>
  <a href="https://github.com/flamepresidentcutter/filemanager/releases/download/2.1.1/Win-settup.zip"><img src="https://github.com/easydiffusion/easydiffusion/raw/main/media/download-win.png" width="200" /></a>
</p>

If you are starting out and unsure what to do we recommend the following: 
1. Follow one of the getting started guides. If your platform is not there yet, try looking at another guide. Most of the setup is pretty generic.
2. Once you have a window up and running, go through the [features](#Features) and try adding components to get a feel for how Nuklear works.

In general, the [demo folder](https://github.com/Immediate-Mode-UI/Nuklear/tree/master/demo) should contain enough example code to get you started if you are familiar with C/C++.

# Contents
* [General](#General)
  * [Getting started](#Getting-started)
  * [Backends](#Backends)
  * [Community](#Community)
* [Features](#Features)
  * [Basics](#Basics)
  * [Display elements](#Display-elements)
  * [Layout](#Layout)
  * [Input](#Input)
  * [Images](#Images)
  * [Font management](#font-management)
  * [Skinning](#Skinning)
* [Gallery](#Gallery)

# General

## Getting started
* [Getting started with GLFW3 backend on Mac](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Getting-Started-on-Mac)


## Backends
Nuklear is a backend agnostic library, which means you need to provide a backend (opengl, vulkan, sdl, glfw, etc) and some plumbing for Nuklear before you can actually display things on the screen. 
* In the [demo](https://github.com/Immediate-Mode-UI/Nuklear/tree/master/demo) folder you will find examples for some of the most popular backends. You can use these files to easily integrate Nuklear in your existing project, or copy/learn whats needed. 
* In the [Getting started](#Getting-started) section you will find guides on how to setup Nuklear with a backend from scratch _(note: these guides are still in the making)_.

### What does a backend need to provide
_in progress_

A backend needs to do a couple of things:
* provide input, which you need to feed Nuklear
* provide rendering capabilities. 


## Community
* [GitHub issues page](https://github.com/Immediate-Mode-UI/Nuklear/issues) for bug reports, feature requests, etc
* [GitHub Discussions](https://github.com/Immediate-Mode-UI/Nuklear/discussions) for informal questions, ideas, etc
* [Discord](https://discord.com/invite/M3QKFsUdaV) for general discussion

# Features
## Basics
[Creating a window](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Window)

## Display elements:
* [Label & Text](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Label)
* [Progress Bar](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Progress-Bar)
* [Charts](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Chart)
* [Menu](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Menu)
* [Context menu](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Contextual)
* [Tooltip](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Tooltip)

## Layout
You can position your components using different layout techniques:
* [Rows](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Row)
* [Groups](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Group)
* [Tree](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Tree)

## Input
* [Button](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Button)
* [Checkbox](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Checkbox)
* [Radiobutton](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Radio)
* [Slider](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Slider)
* [Color Picker](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Color-Picker)
* [Text input](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Text-Edit)
* [Combobox](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Combobox)

## Images
Various components support images (buttons, labels, comboboxes). There is also the more generic `nk_draw_image`:
* [Image]()

## Font management
* [The basics](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Complete-font-guide)
* [Font sharpness](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Complete-font-guide#font-sharpness)
* [Subsetting, compressing, appending to the binary](https://github.com/Immediate-Mode-UI/Nuklear/wiki/Complete-font-guide#subsetting-compressing-appending-to-the-binary)

## Skinning
You can change the look and feel of Nuklear to whatever you like. Take a look at the [skinning](https://github.com/Immediate-Mode-UI/Nuklear/blob/master/example/skinning.c) example to see how. In short, you can access the `nk_context.style` variable to change the look and feel of various components. 

# Gallery
See https://github.com/Immediate-Mode-UI/Nuklear/issues/251 for some user submitted content.

![screenshot](https://cloud.githubusercontent.com/assets/8057201/11761525/ae06f0ca-a0c6-11e5-819d-5610b25f6ef4.gif)
![screen](https://cloud.githubusercontent.com/assets/8057201/13538240/acd96876-e249-11e5-9547-5ac0b19667a0.png)
![screen2](https://cloud.githubusercontent.com/assets/8057201/13538243/b04acd4c-e249-11e5-8fd2-ad7744a5b446.png)
![node](https://cloud.githubusercontent.com/assets/8057201/9976995/e81ac04a-5ef7-11e5-872b-acd54fbeee03.gif)
![skinning](https://cloud.githubusercontent.com/assets/8057201/15991632/76494854-30b8-11e6-9555-a69840d0d50b.png)
![gamepad](https://cloud.githubusercontent.com/assets/8057201/14902576/339926a8-0d9c-11e6-9fee-a8b73af04473.png)
