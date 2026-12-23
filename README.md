# An upper bound on successive terms of Shentu's subset counting sequence

## Original statement

Set $a(1)=1$, $a(2)=2$ and $a(3)=3$. For every integer $n\ge4$, let $a(n)$ count the subsets $S\subseteq\{1,\ldots,n-1\}$ for which $\sum_{k\in S}a(k)=n$. Does $a(k+1)\le(3/2)^{1/8}a(k)$ hold for every integer $k\ge78$?

## Source or original work

Buyun Shentu introduced the sequence and the growth questions. His revision of December 6 distinguishes the unproved bound on successive terms from the implication it would yield.

## Definitions and assumptions

Indices are positive integers. Each index may be chosen at most once. Equal values at different indices can be chosen independently, as with $a(1)=a(4)=1$.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Counting subsets of earlier terms whose sum is the current index

https://raw.githubusercontent.com/oeis/oeisdata/40ecb6c02197ffb0e02d362bfb872bcc77d8399b/seq/A400/A400093.seq

Paper 6b2ac914a14114b4401be46b / 3 / root

SHA-256: 31148c79a85976129fc992a40cf3512d70e4bf3b8ac43bddf737e3fa49b8f922

OEIS A400093, revision eleven, line 11, unproved hypothesis in sentences two and three, with the rule in lines 5 and 6

%N A400093 a(n) = n for 1 <= n <= 3. For n >= 4, a(n) is the number of subsets S of {1, ..., n-1} for which the sum of a(k) over k in S equals n.
%C A400093 This is the analog of A229362 in which each earlier term may be used at most once, and equal terms at different positions are counted as different. For example, a(1) and a(4) are two separately selectable 1's.
%C A400093 The three initial terms are prescribed. With the single initial term a(1) = 1 the same rule gives zeros from n = 2 onward; with a(1) = 1 and a(2) = 2 it gives 1's from n = 3 onward.
%C A400093 a(k) > k for 8 <= k <= 20000. Among the first 20000 terms, exactly the first 141 are at most 20000; a(141) = 19941 and a(142) = 20559.
%C A400093 The only descent among the first 20000 terms is a(3) > a(4), and the only equal consecutive terms in this range are a(9) = a(10) = 11 and a(14) = a(15) = 23.
%C A400093 Conjecture: a(n+1) > a(n) for all n >= 15. This would imply a(n) > n for all n >= 8.
%C A400093 It is not known whether a(n) > n for all n >= 8. A conditional result: if a(k+1) <= (3/2)^(1/8)*a(k) for all k >= 78, then a(n) > n for all n >= 8. This hypothesis is itself unproved; it has only been checked by computer for 78 <= k < 20000, where the ratio a(k+1)/a(k) is about 1.044 at k = 78 and about 1.0006 at k = 19999.
