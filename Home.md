library(gridExtra)
library(ggplot2) # Assuming the plots are made with ggplot2

# Your plots
plot1 <- RM_plot(df.rm.d.p) + y + theme(plot.title = element_text(size = 20, face = "bold"))
plot2 <- RM_plot(df.rm.previous.d.p) + y.previous + theme(plot.title = element_text(size = 20, face = "bold"))
plot3 <- SReg_plot(df.reg.d.p) + theme(plot.title = element_text(size = 20, face = "bold"))
plot4 <- Age_plot(df.age.d.p) + theme(plot.title = element_text(size = 20, face = "bold"))
plot5 <- yr01_plot(df.yr01.d.p) + theme(plot.title = element_text(size = 20, face = "bold"))

# Layout matrix
layout <- matrix(c(1, 3, 
                  2, 4,
                  0, 5), byrow = TRUE, nrow = 3)

# Arrange plots based on the layout
grid.arrange(grobs=list(plot1, plot2, plot3, plot4, plot5), layout_matrix=layout)
