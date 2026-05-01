# SynerBETA-NILM

SynerBETA-NILM is a two-stage framework for non-intrusive load monitoring. It combines synthetic appliance-level load generation with parameter-efficient cross-domain load disaggregation.

## Overview

The framework consists of two main components:

- **SynerDiff**, a synthetic load data generation model that combines autoregressive Transformer modeling and diffusion-based residual generation.
- **BETA-NILM**, a Transformer-based NILM model with adapter-based parameter-efficient tuning and efficient attention.

## Research Motivation

NILM models often suffer from data sparsity, domain shift, and limited deployment resources. SynerBETA-NILM aims to improve load disaggregation performance by enriching sparse appliance samples and reducing the adaptation cost under cross-domain settings.

## Status

This repository currently provides the project overview and documentation. Source code will be released after publication.
