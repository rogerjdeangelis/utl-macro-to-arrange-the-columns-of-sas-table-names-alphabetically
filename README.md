# utl-macro-to-arrange-the-columns-of-sas-table-names-alphabetically
Macro to arrange the columns of sas table names alphabetically
    %let pgm=utl-macro-to-arrange-the-columns-of-sas-table-names-alphabetically;

    %stop_submission;

    Macro to arrange the columns of sas table names alphabetically

    macro and related repos on end

    see github for documentation

    Basically

    data want / view=want;;
     retain %utl_sortcolnames(have);
     set have;
    run;quit;

    github
    https://tinyurl.com/bdhfaebr
    https://github.com/rogerjdeangelis/utl-macro-to-arrange-the-columns-of-sas-table-names-alphabetically


    /**************************************************************************************************************************/
    /* INPUT                        | PROCESS                         | END                                                   */
    /* =====                        | =======                         | ===                                                   */
    /* Z3 Y3 X3 Z1 Y1 X1 Z2 Y2 X2   | data want;                      | %put sorted = %utl_sortcolnames(have);                */
    /*                              |  retain %utl_sortcolnames(have);| sorted = X1 X2 X3  Y1 Y2 Y3  Z1 Z2 Z3                 */
    /* 20 30 70 50 40 80 50 80 60   |  set have;                      |                                                       */
    /* 20 40 10 40 20 50 60 80 20   | run;quit;                       | WORK.WANT                                             */
    /* 70 50 30 80 90 20 10 40 70   |                                 | X1 X2 X3  Y1 Y2 Y3  Z1 Z2 Z3                          */
    /*                              |                                 |                                                       */
    /*                              |                                 | 80 60 70  40 80 30  50 50 20                          */
    /* data have;                   |                                 | 50 20 10  20 80 40  40 60 20                          */
    /*  input z3 y3 x3              |                                 | 20 70 30  90 40 50  80 10 70                          */
    /*        z1 y1 x1              |                                 |                                                       */
    /*        z2 y2 x2;             |                                 |                                                       */
    /* cards4;                      |                                 |                                                       */
    /* 20 30 70 50 40 80 50 80 60   |                                 |                                                       */
    /* 20 40 10 40 20 50 60 80 20   |                                 |                                                       */
    /* 70 50 30 80 90 20 10 40 70   |                                 |                                                       */
    /* ;;;;                         |                                 |                                                       */
    /* run;quit;                    |                                 |                                                       */
    /**************************************************************************************************************************/
    /*                   _
    (_)_ __  _ __  _   _| |_
    | | `_ \| `_ \| | | | __|
    | | | | | |_) | |_| | |_
    |_|_| |_| .__/ \__,_|\__|
            |_|
    */

    data have;
     input z3 y3 x3
           z1 y1 x1
           z2 y2 x2;
    cards4;
    20 30 70 50 40 80 50 80 60
    20 40 10 40 20 50 60 80 20
    70 50 30 80 90 20 10 40 70
    ;;;;
    run;quit;

    /**************************************************************************************************************************/
    /* Z3 Y3 X3 Z1 Y1 X1 Z2 Y2 X2                                                                                             */
    /*                                                                                                                        */
    /* 20 30 70 50 40 80 50 80 60                                                                                             */
    /* 20 40 10 40 20 50 60 80 20                                                                                             */
    /* 70 50 30 80 90 20 10 40 70                                                                                             */
    /**************************************************************************************************************************/

    /*
     _ __  _ __ ___   ___ ___  ___ ___
    | `_ \| `__/ _ \ / __/ _ \/ __/ __|
    | |_) | | | (_) | (_|  __/\__ \__ \
    | .__/|_|  \___/ \___\___||___/___/
    |_|
    */

    data want;                       %put sorted = %utl_sortcolnames(have);
     retain %utl_sortcolnames(have); sorted = X1 X2 X3  Y1 Y2 Y3  Z1 Z2 Z3
     set have;
    run;quit;


    /**************************************************************************************************************************/
    /*                                                                                                                        */
    /* %put sorted = %utl_sortcolnames(have);                                                                                 */
    /* sorted = X1 X2 X3  Y1 Y2 Y3  Z1 Z2 Z3                                                                                  */
    /*                                                                                                                        */
    /* WORK.WANT                                                                                                              */
    /*  X1    X2    X3     Y1    Y2    Y3     Z1    Z2    Z3                                                                  */
    /*                                                                                                                        */
    /*  80    60    70     40    80    30     50    50    20                                                                  */
    /*  50    20    10     20    80    40     40    60    20                                                                  */
    /*  20    70    30     90    40    50     80    10    70                                                                  */
    /**************************************************************************************************************************/

    /*
     _ __ ___   __ _  ___ _ __ ___
    | `_ ` _ \ / _` |/ __| `__/ _ \
    | | | | | | (_| | (__| | | (_) |
    |_| |_| |_|\__,_|\___|_|  \___/

    */

    filename ft15f001 "c:/oto/utl_sortcolnames.sas";
    parmcards4;
    %macro utl_sortcolnames(dsn)
      / des="sort column names aphabetically";
     %dosubl(%nrstr(
      %array(vars,values=%utl_varlist(have));
      data havPre;
        array vars[&varsn] $32 v1-v&varsn
          (%do_over(vars,phrase="?",between=comma));
        call sortc(of vars[*]);
        call symputx("lst",catx(" ",of vars[*]));
      run;quit;
      ))
    %mend utl_sortcolnames;
    ;;;;
    run;quit;

    /*        _       _           _
     _ __ ___| | __ _| |_ ___  __| |
    | `__/ _ \ |/ _` | __/ _ \/ _` |
    | | |  __/ | (_| | ||  __/ (_| |
    |_|  \___|_|\__,_|\__\___|\__,_|

    */

    ---------------------------------------------------------------------------------------------------------------------
    https://github.com/rogerjdeangelis/Sorting-columns-of-a-table-in-place-in-a-SAS-dataset
    https://github.com/rogerjdeangelis/utl-keyboard-macros-to-sum-columns-and-rows-create-sequences-and-sort-lines
    https://github.com/rogerjdeangelis/utl-sort-each-column-in-place
    https://github.com/rogerjdeangelis/utl-sort-each-column-independently-from-lowest-to-highest-wps-r-python
    https://github.com/rogerjdeangelis/utl_natural_sorting_to_sort_columns_of_a_dataset_and_dataframe
    https://github.com/rogerjdeangelis/utl-re-ordering-variables-into-alphabetic-order-in-the-pdv-macros-dosubl

    /*              _
      ___ _ __   __| |
     / _ \ `_ \ / _` |
    |  __/ | | | (_| |
     \___|_| |_|\__,_|

    */
