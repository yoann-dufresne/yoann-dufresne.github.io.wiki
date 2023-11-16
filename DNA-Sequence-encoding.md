# Efficient ascii convertion

If c is the ascii representation of a char, you can efficiently translate it to A:0, C:1, T:2, G:3 by using the following code:

```C
  val = (c >> 1) & 0b11
```

# Canonical kmer encoding in dense interval

General encoding of canonical k-mers
Wittler, Roland
10.24072/pcjournal.323 - Peer Community Journal, Volume 3 (2023), article no. e87.
https://peercommunityjournal.org/articles/10.24072/pcjournal.323/