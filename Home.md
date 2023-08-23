bottom_row <- arrangeGrob(
    SReg_plot(df.reg.d.p) + theme(plot.title = element_text(size = 20, face = "bold")),
    Age_plot(df.age.d.p) + theme(plot.title = element_text(size = 20, face = "bold")),
    yr01_plot(df.yr01.d.p) + theme(plot.title = element_text(size = 20, face = "bold")),
    ncol = 3
)

# Now, use the bottom row as one of the plots in a 2x2 grid
grid.arrange(
    RM_plot(df.rm.d.p) + y + theme(plot.title = element_text(size = 20, face = "bold")),
    RM_plot(df.rm.previous.d.p) + y.previous + theme(plot.title = element_text(size = 20, face = "bold")),
    bottom_row,
    ncol = 2
)