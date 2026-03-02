# Module-7-R-Object-S3-vs.-S4-assignment
code for examples of S3 versus S4 as well as the beginning code
?datasets
data("rivers")
head(rivers,6)
list(rivers,6)
isS4(rivers)
typeof(rivers)


#example of S3
person_S3 <- function(name, age) {
  obj <- list(name = name, age = age)
  class(obj) <- "person_S3"
  return(obj)
}

print.person_S3 <- function(obj) {
  cat("Person (S3):", obj$name, "- Age:", obj$age, "\n")
}

p1 <- person_S3("Johnny", 22)
print(p1) 

#Example of S4


setClass(
  "Person_S4",
  slots = list(
    name = "character",
    age = "numeric"
  )
)

setMethod("show", "Person_S4", function(object) {
  cat("Person (S4):", object@name, "- Age:", object@age, "\n")
})

p2 <- new("Person_S4", name = "Ryan", age = 19)
show(p2)
