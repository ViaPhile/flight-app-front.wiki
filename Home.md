 < select id = "listPrimaryContractToReviseWithBasicFilter" parameterType = "AreliPrimaryContractToReviseCriteria" resultMap = "listPrimaryContractToRevise" >
    select distinct tcpr131.no_iden_cont_prim NO_IDT_CTR_PMR, tcpr131.cd_ent_rel_cpt_tie CD_ENT_REL_CPT_TIE, tcpr131.dt_ouv_cont_prim DT_OUV_CONT_PRIM, tcpr131.dt_svt_rev DT_SVT_REV, tcpr131.dt_drn_rev DT_DRN_REV, tcpr131.CD_DEG_RSQ CD_DEG_RSQ, tcpr138.dt_rev_frc DT_REV_FRC, tcpr138.cd_mtf_frc CD_MTF_FRC, tcpr138.cd_utl_rev_frc CD_UTL_REV_FRC, tcpr138.ts_utl_rev_frc TS_UTL_REV_FRC, tcpr138.cd_typ_seg_cfm CD_TYP_SEG_CFM, bgtab.a1mne as CD_CEN_TEN_CPT, trim(tncf103.CD_BLI_SEN_CFM)as CD_BLI_SEN_CFM, trim(tclu101.RF_EXT_CLU)as RF_EXT_CLU, grpAff.lb_abr_grp_afr as LB_ABR_GRP_AFR, trim(tcpr131.CD_ETA_DOS_REV)CD_ETA_DOS_REV, CASE WHEN TARE103.NO_IDT_CTR_PMR IS NULL THEN 'N' ELSE 'O' END BO_TRIGGER
FROM CBSADM.TCPR131 tcpr131
INNER JOIN CBSADM.TCPR134 tcpr134 ON tcpr131.no_iden_cont_prim = tcpr134.no_idt_ctr_pmr
    INNER JOIN CBSADM.TSYS052 BGTAB ON TO_NUMBER(BGTAB.cpnum) = tcpr131.cd_cen_teneur_cpt
    LEFT JOIN CBSADM.TARE103 TARE103 ON TARE103.NO_IDT_CTR_PMR = tcpr131.no_iden_cont_prim AND TARE103.CD_STA_EVT_DCL IN('ENAT', 'VALI')AND ROWNUM < ![CDATA[ <= ]] > 1
    LEFT JOIN(
        select tcpr131.no_iden_cont_prim as no_iden_cont_prim, trim(ttie1d1.lb_abr_grp_afr)as lb_abr_grp_afr
        from CBSADM.TCPR111 tcpr111
        inner join CBSADM.TCPR131 tcpr131 on tcpr111.no_iden_cont_prim = tcpr131.no_iden_cont_prim
            left join CBSADM.TTIE1D2 ttie1d2 ON tcpr111.no_identifiant_tie = ttie1d2.no_idt_tie
            AND ttie1d2.cd_rth_grp_afr_001 = '1-CONSOL'
            AND ttie1d2.dt_fnl_vld_lie = to_date('31/12/9999', 'dd/MM/yyyy')
            left join CBSADM.TTIE1D1 ttie1d1 ON ttie1d2.rf_grp_afr = ttie1d1.rf_grp_afr
            AND ttie1d1.dt_fnl_vld_grp_afr = to_date('31/12/9999', 'dd/MM/yyyy')
            AND ttie1d1.cd_eta_grp_afr = 'VALI'
            where tcpr131.cd_type_cont_prim = 2
            and tcpr111.CD_TYPE_POUV_DISP = 1
            and tcpr111.CD_ETAT_ENREG < ![CDATA[ <  > ]] > 4
            and tcpr111.DT_DEBUT_MANDAT is not null
            and tcpr111.DT_FIN_MANDAT is not null
            and((tcpr111.DT_DEBUT_MANDAT < ![CDATA[ <= ]] > TO_CHAR(current_date, 'YYYY-MM-DD')
                    and(
                        tcpr111.DT_FIN_MANDAT < ![CDATA[ > ]] > TO_CHAR(current_date, 'YYYY-MM-DD')
                        OR tcpr111.DT_FIN_MANDAT = ' '
                            OR tcpr111.DT_FIN_MANDAT = ' - - '))
                or tcpr111.DT_DEBUT_MANDAT = tcpr111.DT_FIN_MANDAT))grpAff ON grpAff.no_iden_cont_prim = tcpr131.no_iden_cont_prim
    INNER JOIN CBSADM.TCPR138 tcpr138 ON tcpr131.no_iden_cont_prim = tcpr138.no_idt_ctr_pmr
    INNER JOIN CBSADM.TNCF103 tncf103 ON tncf103.CD_CEN_TNR_CPT = bgtab.a1mne
    LEFT JOIN CBSADM.TCLU102 tclu102 ON tclu102.NO_IDT_CTR_PMR = tcpr131.no_iden_cont_prim AND TCLU102.DT_FNL_RTH_CLU = TO_DATE('31/12/9999', 'dd/MM/yyyy')
    LEFT JOIN CBSADM.TCLU101 tclu101 ON tclu101.RF_CLU = tclu102.RF_CLU
    where tcpr134.cd_eta_ctr_pmr = 'ACTI'
    and BGTAB.cptab = '0490'
    and tcpr134.dt_fnl_vld_eta = to_date('31/12/9999', 'dd/MM/yyyy')
     < if test = "primaryContractId !=null &amp;&amp; !primaryContractId.isEmpty()" >
    and tcpr131.no_iden_cont_prim =  # {
    primaryContractId
}
 <  / if  >
 < if test = "primaryContractId == null || primaryContractId.isEmpty()" >
    AND(
        (TCPR138.DT_REV_FRC IS NOT NULL
            AND TCPR138.DT_REV_FRC < ![CDATA[ >= ]] >  # {
            minDateProchaineRevision,
            typeHandler = lu.bgl.utils.mybatis.date.LocalDateTypeHandler$Date,
            jdbcType = DATE
        }
            AND TCPR138.DT_REV_FRC < ![CDATA[ <= ]] >  # {
            maxDateProchaineRevision,
            typeHandler = lu.bgl.utils.mybatis.date.LocalDateTypeHandler$Date,
            jdbcType = DATE
        })
        OR(TCPR138.DT_REV_FRC IS NULL
            AND TCPR131.DT_SVT_REV < ![CDATA[ >= ]] >  # {
            minDateProchaineRevision,
            typeHandler = lu.bgl.utils.mybatis.date.LocalDateTypeHandler$Date,
            jdbcType = DATE
        }
            AND TCPR131.DT_SVT_REV < ![CDATA[ <= ]] >  # {
            maxDateProchaineRevision,
            typeHandler = lu.bgl.utils.mybatis.date.LocalDateTypeHandler$Date,
            jdbcType = DATE
        }))
     <  / if  >
     < if test = "ctc != null &amp;&amp; !ctc.isEmpty()" >
        and bgtab.a1mne =  # {
        ctc
    }
 <  / if  >
 < if test = "segmentCP != null &amp;&amp; !segmentCP.isEmpty()" >
    and trim(tcpr138.cd_typ_seg_cfm) =  # {
    segmentCP
}
 <  / if  >
 < if test = "businessLine != null &amp;&amp; !businessLine.isEmpty()" >
    and trim(tncf103.CD_BLI_SEN_CFM) =  # {
    businessLine
}
 <  / if  >
 < if test = "cluster != null &amp;&amp; !cluster.isEmpty()" >
    and trim(tclu101.RF_EXT_CLU) =  # {
    cluster
}
 <  / if  >
 < if test = "grpAffect != null &amp;&amp; !grpAffect.isEmpty()" >
    and trim(grpAff.LB_ABR_GRP_AFR) =  # {
    grpAffect
}
 <  / if  >
 < if test = "niveauRisque != null &amp;&amp; !niveauRisque.isEmpty()" >
    and trim(tcpr131.CD_DEG_RSQ) =  # {
    niveauRisque
}
 <  / if  >
order by tcpr131.dt_svt_rev ASC
<  / select >

