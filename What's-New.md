| RRTM SW Version | Release Date | Modifications |
| :---: | :---: | :--- |
| v2.7.1 | March 2010 | Internal Release Only
      * rrtm.f: Add two more digits to the read statement for the SOLVAR variable (statement 9020) |
| v2.7 | July 2006 | Internal Release Only
	* Modified READAER routine in rrtm.f: Wavelength for calculation of aerosol optical depth
	in each band is now fixed, rather than calculated for each run.  The fixed wavelength was 
	determined from comparisons with CHARTS runs.  This wavelength is slightly modified 
	according to the opacity of the aerosol layer.
	* Updated the water vapor continuum to be consistent with MT_CKD.  
	lblrtm_v9.4_f90_pgi_linux_sgl (mt_ckd_1.2), linefile aer_v_1.0 and lnfl_v2.1 were used 
	for this update.
	* Modified Band 28 in taumoldis.f to set the optical depth to "TAURAY" only when the
	gaseous optical depth contribution is negative.  This will happen for extreme (cold)
	atmospheres.
	* Increased maximum number of computational layers allowed by disort.f |
| v2.6 | July 2005 | Internal Release Only
	* Updated revision statements in RDI1MACH.f and extra.f.  Codes
	are compatible with rrtm_lw.
	* Modified delta-m scaling variables in rtrdis.f to account for
	cosine response option
	* Text output changes and PI value change to rrtm.f
	* Updated rrtatm.f to be compatible with lblatm.f CVS revision 9.3
	* Updated makefiles |
| v2.5 | April 2004 | Public Release
	* Updated DISORT v1 to DISORT v2 to be compatible with version of DISORT in the RRTM_LW code
	* Improved cloud properties routine to:
		a)include scattering properties of spheres, based on the 
		parameterization by Key et al. in the STREAMER RT code.  
		b) to output a file (OUT_CLD_RRTM) with the cloud scattering 
		properties by layer. 
		c) changed name of cldprop_sw.f to cldprop.f to be 
		consistent with RRTM_LW structure.
	* Updated atmospheric properties module RRTATM to be compatible with the most recent version 
          of LBLATM v8.1.
	* Fixed error in the last declared digits of "pi".
	* Removed unnecessary duplicate calculations, which occurred for option IOUT=98.
	* Added new solar variability option (ISOLVAR)
	* Changed number of significant digits in the net flux output in OUTPUT_RRTM.  
          This was necessary for the stratospheric adjustment routine required for the 
          Boeing project.
	* Changed format statement in subroutine readaer to allow more than 4 aerosol layers 
          (naer, format statement 9010).
	* Updated instruction manual.
	* Modified makefiles to be double precision, as required to keep robust results from DISORT.
	* Added patent statement to each module. |
| v2.4.1 | October 2002 | Public Release
	* Bug repair in readaer subroutine in rrtm.f
	* Updated makefiles to be consistent with other AER makefiles |
| v2.4 | April 2002 | Public Release
	* Addition of Q. Fu ice particle parameterization
	* To incorporate the Fu parameterization required the explicit calculation outside of 
          DISORT of the delta-m scaling method for all species (cloud, aerosol, gases). |
| v2.3 | October 2001 | Public Release
	* Cosine response, Delta-M method added
	* Incorporated ability to calculate fluxes using a instrumental cosine response.  
	* Incorporated ability to output either delta-m or true fluxes.
	* Repaired all revision numbers and output so OUTPUT_RRTM file will have revision numbers. |
| v2.2.1 | September 2001 | Internal Release
	* Fixed minor bug in rrtm aerosol routine.
	* This version will be distributed to Tim Shippert on September 21, 2001, for 
          implementation into the broadband QME. |
| v2.2 | August 2001 | Internal Release
	* Liquid water clouds added using Hu and Stamnes parameterization
	* This version was distributed to Judy Curry, James Pinto, Dana Lane, Brian Soden, 
          and a Finnish group in August 2001. |