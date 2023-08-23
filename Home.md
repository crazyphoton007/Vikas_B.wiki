library(ggplot2)
library(gridExtra)

# Create a blank ggplot
blank_plot <- ggplot() + theme_void()

# Use nested grid.arrange
grid.arrange(
  grobs = list(
    RM_plot(df.rm.d.p) + y,
    RM_plot(df.rm.previous.d.p) + y.previous,
    SReg_plot(df.reg.d.p),
    blank_plot,  # blank plot to shift the plots on the second row to the right
    Age_plot(df.age.d.p),
    yr01_plot(df.yr01.d.p) + theme(plot.title = element_text(size = 15, face = "bold"))
  ),
  ncol = 3
)
