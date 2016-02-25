Welcome to the PPM_RC wiki!

# guide-lines in PPM_RC coding
-------------------------------------
## style:
 * all FORTRAN keywords and statements are in capital letters
 * functions and subroutines from PPM library called with initiative ppm_ , like:

      `CALL ppm_util_time(t0)`

* functions and subroutines from PPM_RC library called with initiative ppm_rc , like:

      `CALL ppm_rc_defaults(info)`

* functions and subroutines from MPI library called with initiative MPI , like:

      `CALL MPI_Init(info)`

* PPML macros called in small letters, like:

       `or_fail("ppm_rc_defaults failed")`

       `or_fail_MPI("MPI_Comm_Rank failed.")`

       `stdout("Initialization took: ",'tinit-t0'," secs.")`
