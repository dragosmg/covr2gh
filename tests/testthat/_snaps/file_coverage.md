# file_coverage_digest() works

    Code
      file_coverage_digest(cov)
    Output
      # A tibble: 6 x 2
        file_name         coverage
        <chr>                <dbl>
      1 R/augment_cnp.R      100  
      2 R/cnp.R               70.6
      3 R/decompose_cnp.R    100  
      4 R/extract.R           83.3
      5 R/validate_cnp.R      93  
      6 Overall               92.3

# file_coverage_digest() complains

    Code
      file_coverage_digest(mtcars)
    Condition
      Error:
      ! `coverage` must be a coverage object, not a <data.frame> object.

# combine_file_coverage works

    Code
      combine_file_coverage(head_coverage, base_coverage)
    Output
      # A tibble: 2 x 4
        file_name   coverage_head coverage_base  delta
        <chr>               <dbl>         <dbl>  <dbl>
      1 R/add_one.R          40            50   -10   
      2 Overall              33.3          37.5  -4.20

# compose_file_coverage_details works

    Code
      compose_file_coverage_details(file_cov)
    Output
      ### Files with changes in coverage
      
      |File name | Coverage head| Coverage base| &Delta; |              |
      |:---------|-------------:|-------------:|:-------:|:------------:|
      |R/foo.R   |         56.2%|         52.1%|  4.10   |  :arrow_up:  |
      |R/bar.R   |         43.5%|         12.5%|  31.00  |  :arrow_up:  |
      |R/baz.R   |        78.34%|        84.23%|  -5.89  | :arrow_down: |
      |Overall   |        60.34%|         54.5%|  5.84   |  :arrow_up:  |

