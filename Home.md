sum(is.na(h2h.match.df.final2))
[1] 374
> h2h.match.df.final2[is.na(h2h.match.df.final2)]
Error in `[.data.table`(h2h.match.df.final2, is.na(h2h.match.df.final2)) : 
  i is invalid type (matrix). Perhaps in future a 2 column matrix could return a list of elements of DT (in the spirit of A[B] in FAQ 2.14). Please report to data.table issue tracker if you'd like this, or add your comments to FR #657.

any(apply(h2h.match.df.final2, 2, function(col) any(grepl("&", col))))
