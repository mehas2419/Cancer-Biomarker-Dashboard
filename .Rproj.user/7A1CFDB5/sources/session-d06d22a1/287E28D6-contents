library(shiny)
library(ggplot2)
library(readr)

data <- read_csv("biomarker_data.csv")

ui <- fluidPage(
  
  titlePanel("Cancer Biomarker Dashboard"),
  
  sidebarLayout(
    sidebarPanel(
      selectInput(
        "gene",
        "Select Gene:",
        choices = unique(data$Gene)
      )
    ),
    
    mainPanel(
      plotOutput("boxplot")
    )
  )
)

server <- function(input, output) {
  
  filtered_data <- reactive({
    data[data$Gene == input$gene, ]
  })
  
  output$boxplot <- renderPlot({
    
    ggplot(filtered_data(),
           aes(x = Cancer_Type,
               y = Expression_Level,
               fill = Cancer_Type)) +
      
      geom_boxplot() +
      theme_minimal() +
      labs(
        title = "Gene Expression Analysis"
      )
  })
}

shinyApp(ui = ui, server = server)