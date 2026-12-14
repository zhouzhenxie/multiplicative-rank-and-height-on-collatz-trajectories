# P07 · Multiplicative rank and height on Collatz trajectories

**Collatz 轨道的乘法秩与高度**

Consolidated draft · 合并草稿

[PDF](P07.pdf)　[TeX](main.tex)　[Code · 复算程序](checks/)　[Collection · 九篇合稿](https://github.com/zhouzhenxie/collatz-ab/blob/main/PAPERS.md)

From each odd state of a positive Collatz cycle, remove all factors supported on a finite set $S$ of primes containing 2 and 3. Suppose the resulting values belong to one coset of a multiplicative group of rank $d$. Write $r=d+|S|$. The original maximum odd state $Y$ satisfies $\ln Y\le(\sqrt{2\ln 3}+o(1))r\sqrt{\ln r}$ as $r$ grows. On a finite trajectory the same bound applies if a peak has at least $r\lceil(\ln r)^{1/8}\rceil^3$ preceding odd-map steps.

取包含 2 和 3 的有限素数集 $S$。从正整数 Collatz 周期的每个奇数状态中除尽这些素因子，假设所得值同属一个秩为 $d$ 的乘法群的陪集。记 $r=d+|S|$，则周期中的最大奇数状态满足上式的渐近界。对有限轨道，上界的一个充分条件是在某次达到峰值前已有至少 $r\lceil(\ln r)^{1/8}\rceil^3$ 次奇数映射迭代。

## Reproduction · 复算

Seven scripts test finite parts of the proof, including [valuation projections](checks/check_variable.py), [shift classes](checks/check_shifts.py) and [moment records](checks/check_capacity.py).

七个程序检验赋值投影、平移分类和矩记录等有限步骤。渐近公式没有给出小秩时的数值门槛。

Run from the repository root with Python 3.12 and assertions enabled. 在仓库根目录执行以下命令，保留 Python 断言。

```sh
sha256sum -c SHA256SUMS --quiet
python3 -B verify_paper.py
```

Use `python3 -B verify_paper.py --build` to check the PDF against the TeX sources with Tectonic and Poppler. 已缓存 TeX 依赖时可加 `--offline` 离线重编。

## Research status · 研究状态

The manuscript discloses generative AI assistance and awaits independent human peer review. Whether one positive integer can generate infinitely many consecutive A/B blocks remains open.

文稿已披露生成式 AI 的使用，尚未经独立人工同行评议。单个正整数能否连续走完无穷多个 A/B 块仍未解决。

[Project · 总仓库](https://github.com/zhouzhenxie/collatz-ab)　[Combined PDF · 合订本](https://github.com/zhouzhenxie/collatz-ab/blob/main/Collatz-AB-nine-papers.pdf)　[Versions · 版本与勘误](https://github.com/zhouzhenxie/collatz-ab/blob/main/docs/VERSIONS.md)
