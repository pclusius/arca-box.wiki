This tab lets you send in some special options that are not otherwise incorporated in the GUI. These are typically advanced and/or experimental options. This is also a convenient tool for further model development since declaring variables in the input module (NML_CUSTOM, in Input.f90) makes them available practically anywhere in the model. All Custom options are saved and loaded from the INITFILE.

You can access the list of current custom options from Menu: Tools → Print custom commands cheat sheet.
Here LOG=LOGICAL, REA=REAL(dp), INT=INTEGER, CHR=CHARACTER


List of Custom commands; can be set in Run ARCA -> Custom model options

    TYPE UNIT  NAME                       Options, (default), DESCRIPTION
    ----|-----|--------------------------|---------------------------------------

    LGCL       USE_RAOULT                  T/F (T): When T, use Raoult's law, the
                                           solute effect to the saturation
                                           concentration. Should generally always
                                           be T.
    ________________________________________________________________________________

    REAL sec   START_TIME_S                (0) If > 0, the simulation clock will
                                           be set to this time when the
                                           integration loop starts. By default the
                                           simulation clock starts at oo:oo
                                           (midnight). A caveat is that if
                                           background aerosols are initialized for
                                           example for 1 hour, and
                                           start_time_s>3600, there will be no
                                           initialization for particles. If the
                                           initialization is set to 2 hours,
                                           particles are constrained one hour. The
                                           model assumes that the input files
                                           still start at time zero (specifically,
                                           the first time stamp is subtracted from
                                           the time vector). Therefore, if the
                                           input data must contain some values at
                                           midnight, it is sufficient to have a
                                           row of zeros (one in each column) in
                                           the beginning of the input file (after
                                           the header).
    ________________________________________________________________________________

    REAL       DMPS_MULTI                  (1e6) The conversion factor to convert
                                           the number concentration values in the
                                           background particle file from
                                           particles/cm3 to particles/m3.
    ________________________________________________________________________________

    CHRC       INITIALIZE_WITH             Path to a similar simulation which is
                                           used as initialization for the current
                                           run. Works only with constant time
                                           step.
    ________________________________________________________________________________

    INTG       INITIALIZE_FROM             (0) Index to the place in the files
                                           used in the initialization. If 0, last
                                           value is used.
    ________________________________________________________________________________

    REAL       VP_MULTI                    (1.0) Factor for pure liquid saturation
                                           vapour pressures. Used for sensitivity
                                           test.
    ________________________________________________________________________________

    INTG       LIMIT_VAPOURS               (0) if >0, only the first n compounds
                                           in the VAP_NAMES are taken to condense
                                           on particles
    ________________________________________________________________________________

    REAL h     END_DMPS_PARTIAL            (0) If >0, will terminate
                                           USE_DMPS_PARTIAL after this time (in
                                           simulation hours).
    ________________________________________________________________________________

    LGCL       NO2_IS_NOX                  T/F (F) If T, NO2 input is considered
                                           as NOX. NO2 concentration will be
                                           calculated inside the model by
                                           subtracting NO from NOX.
    ________________________________________________________________________________

    LGCL       NO_NEGATIVE_CONCENTRATIONS  T/F (T): If T, all concentrations and
                                           environmental variables will be
                                           max(0,<input>) (T after it has been
                                           converted from �C to K)
    ________________________________________________________________________________

    REAL h     FLOAT_CHEMISTRY_AFTER_HRS   (1e100): Stops updating gas phase
                                           concentrations with input values after
                                           this time. Affects both concentrations
                                           and emissions
    ________________________________________________________________________________

    REAL h     FLOAT_CONC_AFTER_HRS        (1e100): Same as previous, but only for
                                           concentrations
    ________________________________________________________________________________

    REAL h     FLOAT_EMIS_AFTER_HRS        (1e100): Same as previous, but only for
                                           emissions
    ________________________________________________________________________________

    LGCL       USE_RH_CORRECTION           T/F (T) Use RH correction for H2SO4
                                           condensation
    ________________________________________________________________________________

    REAL s     DT_UPPER_LIMIT              (150.0,150.0,150.0) Three-element
                                           vector for the upper limits for the
                                           time steps CCH, COA and DEP, used with
                                           time step optimization.
    ________________________________________________________________________________

    LGCL       ENABLE_END_FROM_OUTSIDE     T/F (T) This option enables graceful
                                           termination of the simulation during
                                           the simulation. It is done by creating
                                           a file called ENDNOW.INIT in the output
                                           folder. The file must contain only one
                                           word STOP. If T, the existence of this
                                           file file is checked each time the
                                           model is in PRINT_INTERVAL. If found,
                                           the output files are finalized and the
                                           simulation stops. The procedure is a
                                           one-button operation in the GUI.
    ________________________________________________________________________________

    REAL /cm3  MIN_CONCTOT_CC_FOR_DVAP     (1000) If time step optimization is
                                           used, the changes to control the time
                                           steps are not calculated for gases
                                           whose concentration is below this
                                           limit.
    ________________________________________________________________________________

    REAL       ALPHA_COA                   (1.0) sticking coefficient for
                                           coagulation
    ________________________________________________________________________________

    LGCL       KELVIN_TAYLOR               T/F (F): approximate Kelvin equation
                                           with first 2 terms of the Taylor
                                           series. Only used for comparison with
                                           some older models.
    ________________________________________________________________________________

    REAL N/m2  SURFACE_TENSION             (0.05) Common surface tension for
                                           liquid phase organic compounds
    ________________________________________________________________________________

    CHRC       HARD_CORE                   ('GENERIC'): Name of the
                                           non-evaporating generic composition,
                                           used for initialized particles and
                                           those from nucleation. Can be thought
                                           as primary particles. Must be the last
                                           item in the VAP_NAMES file.
    ________________________________________________________________________________

    REAL kg/m3 ORGANIC_DENSITY             (1400) Common liquid phase density for
                                           organic compounds
    ________________________________________________________________________________

    REAL kg/m3 HARD_CORE_DENSITY           (1400) Density of the GENERIC
    ________________________________________________________________________________

    REAL       NPF_DIST                    (1.15) multiplied with
                                           MIN_PARTICLE_DIAM to get the upper
                                           diameter where the nucleated particles
                                           are distributed. Majority of the
                                           clusters will be assigned in
                                           MIN_PARTICLE_DIAM.
    ________________________________________________________________________________

    CHRC       INIT_ONLY                   Comma-separated list of time dependent
                                           input variables. These variables will
                                           only be initialized in the first time
                                           step; later they are not anymore
                                           updated from the prescribed/input. This
                                           makes only sense for compounds that are
                                           under DEFVAR in the chemistry scheme.
    ________________________________________________________________________________

    LGCL       NETCDF_OUT                  (T) Write netCDF4 output. If F NetCDF
                                           files are omitted (and all information
                                           stored there). Other output is
                                           unchanged.
    ________________________________________________________________________________

    INTG       BINARY_FILE                 (0) If > 0, will write a binary file of
                                           chemical compounds AT EACH TIMESTEP.
                                           1=float32, no header, 2=float64,with
                                           first value=dt, second value=nConc, 3rd
                                           value=nTime, Rest=concentrations
    ________________________________________________________________________________

    LGCL       FINAL_CHEM_TXT              (F) Write final chemistry
                                           concentrations to a text file.
    ________________________________________________________________________________

    LGCL       USE_OLD_COMPOSITION         When updating from dmps assign new
                                           particles with the previous
                                           composition. Seems unstable
    ________________________________________________________________________________

    LGCL       PP_H2SO4_TO_AMM_SULFATE     (F) True if particle phase H2SO4 is
                                           neutralized with NH3, if available.
    ________________________________________________________________________________

    LGCL       VBS_CSAT                    (F) If the vapor pressure A and B
                                           constants are Csat(300 K) [log10(µg
                                           m^-3)] and enthalpy [kJ mol-1 K-1] as
                                           used in VBS, set to True.
    ________________________________________________________________________________

    LGCL       PARAM_AGING                 (F) True if particle phase vapors are
                                           converted to non-evaporating according
                                           to <AGING_EXPONENT>
    ________________________________________________________________________________

    CHRC       VBS_NAMES                   ULVOC | ELVOC | LVOC | SVOC | IVOC |
                                           REST. The names of the VBS bins
    ________________________________________________________________________________

    REAL       VBS_LIMITS                  -8.5 -4.5 -0.5 2.5 6.0 [log10(µg m^-3)]
                                           Limits between VBS classes
    ________________________________________________________________________________

    LGCL       VBS_ONLY                    temporary for the MCMC tool
    ________________________________________________________________________________

    REAL s     LAST_VBS_BINNING_S          When summing all the vapours based on
                                           their VBS bins, don't update the bin
                                           classes after this time
    ________________________________________________________________________________

    INTG       AGING_EXPONENT              (1) particle aging reaction order. 1:
                                           first order reaction where the reaction
                                           rate constant comes from
                                           <AGING_HL_HRS>. 2: second order
                                           bimolecular self reaction determined by
                                           <AGING_K>.
    ________________________________________________________________________________

    REAL h     AGING_HL_HRS                Halflife of organic particle phase
                                           compounds in hours.
    ________________________________________________________________________________

    REAL       AGING_K                     (1e-23,1e-23,1e-23,1e-23,1e-23,1e-23)
                                           [molec^-1 s^-1] second order rate
                                           constants for second order
                                           polymerisation of
                                           [ULVOC,ELVOC,LVOC,SVOC,IVOC,REST]
                                           inside particles.
    ________________________________________________________________________________

    REAL s     START_CHEM                  Time in seconds to start chemistry.
    ________________________________________________________________________________

    REAL s     STOP_CHEM                   Time in seconds to stop chemistry.
    ________________________________________________________________________________

    REAL s     START_AER                   Time in seconds to start condensation
                                           and coagulation.
    ________________________________________________________________________________

    REAL s     STOP_AER                    Time in seconds to stop condensation
                                           and coagulation.


#### Calculate GR for ranges:

If Condensation is used (and Aerosol module is on), growth rate (nm/hrs) is calculated as average of some diameter range. The output is only shown in the screen prints (Growth rates for each bin in nm/hrs are still saved in Particles.nc). The ranges are defined here as comma separated list. The range always starts with the smallest diameter: for example 3e-9,10e-9,20e-9 will show


    | Sizes: 1.1   -->   3.0   -->   10.0   -->   20.0 [nm]   |
    | GR:        6.22E-02    6.75E-02     1.89E-01     [nm/h] |
