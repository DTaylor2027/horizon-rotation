# Replication data and verification code

Dylan Taylor. *Replication Data for: Horizon rotation and photon-ring periods under four pointwise energy conditions (manuscript v3)*. Harvard Dataverse. Materials for manuscript v3.

[Harvard Dataverse dataset DOI 10.7910/DVN/JJBAK1](https://doi.org/10.7910/DVN/JJBAK1)

Submitted for administrative review on 22 December 2026. The DOI and files may become publicly accessible only after Harvard releases the dataset. The replication materials are submitted under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

Use the dataset citation on Harvard Dataverse, including its own version number. The manuscript tag and the dataset version are separate. The archive checksum identifies the precise inputs and code used here.

## What to download

- **horizon-v3-replication.tar.gz** contains the inputs, C++ and Python sources, machine-readable outputs, environment details, reference logs and a file manifest.
- **coefficients.json** contains the exact coefficient table and constants used in Sections 3 and 11.
- **observables.json** gives decimal intervals for the three Section 10 rows and four Appendix A rows.
- **traversals.json** records the domains and five sets of interval subdivision counts.
- **README.txt** explains field definitions, units and reconstruction. **SHA256SUMS.txt** lets readers compare the downloaded bytes with the reference hashes.

## Verify the source package

SHA-256 for horizon-v3-replication.tar.gz

~~~text
53263e57f798e9857e6f8dcbff73b8f8447f04d362518d046831bc7dbd58d7f9
~~~

After inspecting the files, extract the archive and open the horizon-v3 directory. In a disposable environment with Python 3.10 or later run the local scalar and arithmetic checks.

~~~sh
python3 -I -S -B horizon_portable.py
python3 -I -S -B test_portable.py
python3 -I -S -B export_data.py
~~~

The full computation needs the x86-64 Linux environment and dependencies described in the archived README.md. With assertions enabled and the documented floating-point environment, run

~~~sh
python3 -B -P replay.py --full
~~~

The local examples alone cannot establish coverage of all points. Consult Section 7 and Appendix B before interpreting the full traversal logs. The computational evidence concerns an effective stress tensor on the specified manifold.
