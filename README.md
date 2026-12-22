# Cyc-VAE

Cyclic peptides are considered next-generation therapeutics because of their high binding affinity and stability. We present a hierarchical computational framework that combines a Gated Recurrent Unit-based Variational Autoencoder (VAE) with Metropolis-Hastings (MH) sampling, physics-based docking, and MD simulations for the de novo design of cyclic peptide binders targeting MDM2 protein, a key regulator of the tumour suppressor p53. The GRU-based VAE was trained on peptide sequences to learn sequence syntax, and MH sampling conditioned on machine-learning classifiers was used to navigate the latent space toward high-affinity MDM2 binders. For each model (Pretrain, Fine-tune 1, Fine-tune 2, and Fine-tune 3), 150 peptides spanning 7-22 residues were selected, and their structures were predicted with HighFold and docked to MDM2 with HADDOCK. Iterative fine-tuning through Fine-tune 1, Fine-tune 2, and Fine-tune 3 progressively enriched high-affinity candidates, from which three peptides were selected, and their binding affinities were predicted with PRODIGY. The best parent binder, c[CCKKRRFFYYW], was then subjected to structure-guided scanning and optimization, including alanine scanning, focused library screening, two rounds of saturation mutagenesis, ProteinMPNN redesign, and manual truncation, yielding the final optimized peptide c[DPKNRFCG] (predicted Kd = 6.1 nM). MD simulations comparing the precursor c[DPKNRFVEG] with c[DPKNRFCG] showed that the final optimized peptide is predicted to form a more stable complex, with a more persistent hydrogen-bond network, more favourable MM/PBSA binding free energy, and a deeper, better-defined free-energy minimum. This work illustrates a potentially generalizable framework for the de novo design and structure-guided optimization of cyclic peptide binders.


Authors

Adeeba Khadim#, Alexey Tarabarov#, Zubia Gulzar, Syed Najeeb uz Zaman Haider, Chuanguang Qin*

School of Chemistry and Chemical Engineering, Northwestern Polytechnical University, Xi’an, Shaanxi 710129, P. R. China

#Contributed equally and can be considered co-first authors

*Corresponding author E-mail address: qinchg@nwpu.edu.cn (Chuanguang Qin)
