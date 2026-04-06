// This pseudocode is intended to display
// employee net pay values. All employees have a standard
// $45 deduction from their checks.
// If an employee does not earn enough to cover the deduction
// an error message is displayed.
// This example is modularized.
start
   Declarations
      string name
      string EOFNAME = ZZZZ
   while name not equal to EOFNAME
      housekeeping()
   endwhile
   while name not equal to EOFNAME
      mainLoop()
   endwhile
   while name not equal to EOFNAME
      finish()
   endwhile
stop

housekeeping()
   output "Enter first name or ", EOFNAME, " to quit "
return

mainLoop()
   Declarations
      num hours
      num rate
      num DEDUCTION = 45
      num net
   output "Enter hours worked for ", name
   input hours
   output "Enter hourly rate for ", name
   input rate
   gross = hours * rate
   net = gross - DEDUCTION
   if net > 0 then
      output "Net pay for ", name, " is ", net
   else
      output "Deductions not covered. Net is 0."
   endif
   output "Enter next name or ", EOFNAME, " to quit "
   input name
return

finish()
   output "End of job"
return


// Corrected Modular Pseudocode for Employee Net Pay
// Student Name: Brandon Sharpe
// Filename: modular_payroll_Brandon Sharpe.txt
// Ensures proper modular flow and global variable access

start
   Declarations
      string name
      string EOFNAME = "ZZZ"  // Error Fixed: Added quotes for string literal
      num DEDUCTION = 45      // Moved to global for consistency

   // Step 1: Call housekeeping once to get the first name
   housekeeping()

   // Step 2: Use ONE while loop to process all employees
   while name not equal to EOFNAME
      mainLoop()
   endwhile

   // Step 3: Call finish once when the loop is done
   finish()
stop

housekeeping()
   output "Enter first name or ", EOFNAME, " to quit "
   input name  // Error Fixed: Added the missing input command
return

mainLoop()
   Declarations
      num hours
      num rate
      num gross
      num net
   
   output "Enter hours worked for ", name
   input hours
   output "Enter hourly rate for ", name
   input rate
   
   gross = hours * rate
   
   if gross >= DEDUCTION then
      net = gross - DEDUCTION
      output "Net pay for ", name, " is ", net
   else
      output "Deductions not covered. Net is 0."
   endif

   // Get the next name to keep the loop moving
   output "Enter next name or ", EOFNAME, " to quit "
   input name
return

finish()
   output "End of job"
return

