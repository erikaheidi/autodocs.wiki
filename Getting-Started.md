## Introduction
Welcome to the autodocs wiki!

Autodocs is a PHP library designed to facilitate building highly customizable automated docs based on simple templates. It provides a layer of abstraction on top of which you can create your own documentation factory.

Pages are defined as classes that follow a known interface. Data sources can be autoloaded as JSON cache files, a design that facilitates distributed setups where data comes from varied sources. This distributed approach facilitates integrating Autodocs with existing workflows and pipelines, especially when using GitHub Actions.

## Adding Autodocs to your Minicli Project

Autodocs was designed to be used as a service within [Minicli](https://docs.minicli.dev) applications. From your Minicli app, start by requiring the Autodocs library with:

```shell
composer require erikaheidi/autodocs
```

Next, you should [configure Autodocs](https://github.com/erikaheidi/autodocs/wiki/Configuration). The recommended way to do so is by creating an `autodocs.php` configuration file in the `config` folder of your Minicli app. Check the page on Configuring Autodocs for more details on the required options and what they mean.