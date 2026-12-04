# OS Page Replacement Simulator

An interactive desktop GUI built with Python and Tkinter to visualize and compare **FIFO**, **Least Recently Used (LRU)**, and **Optimal** operating system page replacement algorithms.

---

## Features

- **Three Replacement Algorithms:** Compare **FIFO**, **LRU**, and **Optimal** side by side on the same input.
- **Interactive Memory Grid:** Visualizes frame states, highlighted page hits, and `HIT` / `FAULT` badges across every step.
- **Step-by-Step Execution Log:** Detailed table showing requested pages, current frames in memory, status, and replaced victim pages.
- **Live Metrics Dashboard:** Automatically calculates Total References, Page Faults, Page Hits, Hit Ratio, and Fault Ratio.
- **Built-in Visual Guide:** Includes a scrollable in-app guide explaining inputs and simulation behavior.

---

## Requirements

- **Python 3.7+**
- **Tkinter** (bundled with standard Python on Windows & macOS)

> **Linux Users:** If Tkinter is not pre-installed, install it with:
> ```bash
> sudo apt update && sudo apt install python3-tk
> ```

---

## How to Run It

1. Download and extract the project folder from GitHub (or clone the repository).
2. Open your terminal / command prompt and navigate to the extracted project folder:
   ```bash
   cd path/to/Group-4---PT-Final-Project-2108
3. Run the program according to your operating system:
   
    - Windows (Command Prompt / CMD):
    ```bash
    python Project_4_.py
    ```
    - macOS (Terminal):
     ```bash
    python3 Project_4_.py
    ```
     - Linux (Terminal):
    ```bash
    python3 Project_4_.py
    
---

## Project Contributors
<table>
  <tr>
    <th></th>
    <th>Name</th>
  </tr>
  <tr>
    <td>
      <img src="https://scontent.fmnl13-1.fna.fbcdn.net/v/t1.15752-9/942164327_29326525480331383_3314155814482166836_n.jpg?_nc_cat=100&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeGUWwUkHfd2GISdWDdJm7ojNZ0P6aM9ROk1nQ_poz1E6SC8bjKPWhNCEocXnKMt442xOKu3150WeVTqh5qPUBwZ&_nc_ohc=c4pFEq3On_YQ7kNvwF10SzP&_nc_oc=Adp_f9HaosIfUqaSoMYWeyhkzMgzgCK1IJl8P3pCPxdoCqxf_xVlOrDAl-KgGSI_SUM&_nc_zt=23&_nc_ht=scontent.fmnl13-1.fna&_nc_ss=7c3a8&oh=03_Q7cD7AGUU12X8Tdb-hOpVYmWGC51AHaC4Dm4CvbL-mTBpROQxw&oe=6B3A18F6" width="100" />
    </td>
    <td>
      <b>Aquino, Shan Leigh</b><br>
      <a href="https://github.com/25-03495-jpg">
        <img src="https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white" alt="GitHub" />
      </a>
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://avatars.githubusercontent.com/u/330915795?v=4" width="100" />
    </td>
    <td>
      <b>Dolor, John Karl</b><br>
      <a href="https://github.com/karlskiee">
        <img src="https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white" alt="GitHub" />
      </a>
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://scontent.fmnl13-3.fna.fbcdn.net/v/t1.15752-9/942638133_1867703560924261_2689260245618058651_n.jpg?_nc_cat=106&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeFYTKNHnrdJ1He3Xpf0ycPvXmpFnvQSgypeakWe9BKDKoqQx7nRZ9bXc1lLNreD8npLn8bgrYo5Xf7Sb-O0jomd&_nc_ohc=JJOlwyU72sMQ7kNvwHCshns&_nc_oc=AdqB26FtXXGBlqq_ZnIJw0T7HLCTWIKF7397mEiLvJ4YRMiLig3D_y9bkieGq83Z3nE&_nc_zt=23&_nc_ht=scontent.fmnl13-3.fna&_nc_ss=7c3a8&oh=03_Q7cD7AEXP8oGsYxVPHa8Xucbl-pJHyAdnFWtHerwlBQAyu0eTw&oe=6B3A20D9" width="100" />
    </td>
    <td>
      <b>Gaylan, Mark Louie</b><br>
      <a href="https://github.com/25-09777-prog">
        <img src="https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white" alt="GitHub" />
      </a>
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://scontent.fmnl13-5.fna.fbcdn.net/v/t1.15752-9/942179690_1820013372388066_6485857860475720474_n.jpg?_nc_cat=106&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=9f807c&_nc_eui2=AeHt6gA2GwDhN3B90I9Kqt3tJVH5ZnPKGs8lUflmc8oaz_DuJMOBKM50X63s5hOL93OI8pza2hW6PY7s0mAsHieO&_nc_ohc=PrU3Q5v-k3MQ7kNvwHAidFW&_nc_oc=AdpDOH-HxHhlrpIJBR-hAV8CNkD-35qA_P687z5Fvq4tV0Z5Rrs2D61L0drcRWMlR3E&_nc_zt=23&_nc_ht=scontent.fmnl13-5.fna&_nc_ss=7c3a8&oh=03_Q7cD7AFC-0RuAhNNo3cqo8v1QicYHc7m9VHT5eb59ljOQ1jlnA&oe=6B3A0B5F" width="100" />
    </td>
    <td>
      <b>Onde, Gian Simon</b><br>
      <a href="https://github.com/Stack2Stack-Band4Band">
        <img src="https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white" alt="GitHub" />
      </a>
    </td>
  </tr>
</table>
