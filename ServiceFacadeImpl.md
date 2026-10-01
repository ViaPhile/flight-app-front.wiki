`package lu.bgl.art.main.facade;`

`import com.fortis.rsa.securitymanager.SecurityManager;`
`import com.google.gwt.user.server.rpc.RemoteServiceServlet;`
`import lu.bgl.art.dto.main.annotation.MappingSmt;`
`import lu.bgl.art.main.dao.ctg.ArtCtgServiceFacade;`
`import lu.bgl.art.main.dto.CheckNifInput;`
`import lu.bgl.art.main.dto.CheckNifOutput;`
`import lu.bgl.art.main.dto.FormatedMailAdressBank;`
`import lu.bgl.art.main.dto.MailAddressBank;`
`import lu.bgl.art.main.dto.PrimaryContract;`
`import lu.bgl.art.main.dto.PrimaryContractInput;`
`import lu.bgl.art.main.dto.Role;`
`import lu.bgl.art.main.dto.SMTOutput;`
`import lu.bgl.art.main.dto.SMTOutput.SmtState;`
`import lu.bgl.art.main.dto.ThirdPartyPM;`
`import lu.bgl.art.main.dto.ThirdPartyPP;`
`import lu.bgl.art.main.dto.TieHistoRes;`
`import lu.bgl.art.main.dto.TieInput;`
`import lu.bgl.art.main.dto.TieInputForCountryRtsCheck;`
`import lu.bgl.art.main.dto.TieOutputRTSCountry;`
`import lu.bgl.art.main.dto.TieTaxResidence;`
`import lu.bgl.art.main.dto.TieTaxRts;`
`import lu.bgl.art.main.dto.TieUSPerson;`
`import lu.bgl.art.main.dto.User;`
`import lu.bgl.art.main.dto.ctg.CheckNIFFormatInputDTO;`
`import lu.bgl.art.main.dto.ctg.CheckNIFFormatOutputDTO;`
`import lu.bgl.art.main.dto.ctg.CheckTieAeoiRoleOutput;`
`import lu.bgl.art.main.dto.ctg.ConsolidationReglementaireDTO;`
`import lu.bgl.art.main.dto.ctg.CourrierBancaireResumption;`
`import lu.bgl.art.main.dto.ctg.EmployeSER;`
`import lu.bgl.art.main.dto.ctg.FatcaSignaletiquePMDTO;`
`import lu.bgl.art.main.dto.ctg.FatcaStatusTiersDTO;`
`import lu.bgl.art.main.dto.ctg.FourEyesSMT;`
`import lu.bgl.art.main.dto.ctg.ResourceInfo;`
`import lu.bgl.art.main.dto.ctg.ResourceInput;`
`import lu.bgl.art.main.dto.ctg.RoleResumption;`
`import lu.bgl.art.main.dto.ctg.SMTInbox;`
`import lu.bgl.art.main.dto.ctg.SMTInput;`
`import lu.bgl.art.main.dto.ctg.SMTResumption;`
`import lu.bgl.art.main.dto.ctg.StatutReglementaireDTO;`
`import lu.bgl.art.main.dto.ctg.TieHistoResResumption;`
`import lu.bgl.art.main.dto.ctg.TieTaxResidenceResumption;`
`import lu.bgl.art.main.dto.ctg.TieTaxRtsResumption;`
`import lu.bgl.art.main.dto.ctg.TieUSPersonResumption;`
`import lu.bgl.art.main.dto.evt.tie.PrsTypeProvider.Type;`
`import lu.bgl.art.main.dto.evt.tie.RoleIdentifierProvider.Identifier;`
`import lu.bgl.art.main.dto.evt.tie.RoleStateProvider.RoleState;`
`import lu.bgl.art.main.dto.helper.StringHelper;`
`import lu.bgl.art.main.dto.matrix.MatrixInputParameters;`
`import lu.bgl.art.main.dto.matrix.MatrixRole;`
`import lu.bgl.art.main.helper.SmtFieldResolver;`
`import lu.bgl.art.main.helper.SmtMappingHelper;`
`import lu.bgl.art.main.server.matrix.roles.RoleTellerAdvice;`
`import lu.bgl.art.main.share.exception.ArtException;`
`import lu.bgl.art.main.share.facade.ServiceFacade;`
`import lu.bgl.fwk.rsa.integration.ctg.exception.CtgProgramExecutionException;`
`import lu.bgl.services.cards.api.cards.CardsService;`
`import lu.bgl.services.cards.api.details.bean.ActiveContractInput;`
`import lu.bgl.services.servicecontractmanagement.api.ServicesContractManagement;`
`import lu.bgl.services.servicecontractmanagement.api.bean.SafeDepositBoxContract;`
`import lu.bgl.services.servicecontractmanagement.api.bean.SafeDepositBoxContractRequest;`
`import lu.bgl.services.soaihubdataservice.api.authorizedihub.AuthorizedIHUBService;`
`import lu.fwk.rsa.dto.annotation.Dto;`
`import lu.fwk.rsa.dto.serialization.CtgSerializerException;`
`import lu.fwk.rsa.dto.share.PageData;`
`import lu.fwk.rsa.dto.share.PageDataFetcher;`
`import lu.fwk.rsa.dto.share.State;`
`import lu.fwk.rsa.gwt.dto.share.CtgResumptionKey;`
`import lu.fwk.rsa.service.api.RsaFaultException;`
`import net.sf.ehcache.CacheManager;`
`import org.apache.commons.collections.CollectionUtils;`
`import org.joda.time.LocalDate;`
`import org.slf4j.Logger;`
`import org.slf4j.LoggerFactory;`

`import javax.validation.Valid;`
`import javax.validation.constraints.Size;`
`import java.io.Serializable;`
`import java.lang.reflect.Field;`
`import java.util.ArrayList;`
`import java.util.Collections;`
`import java.util.HashMap;`
`import java.util.HashSet;`
`import java.util.List;`
`import java.util.Map;`
`import java.util.Objects;`
`import java.util.Set;`
`import java.util.StringTokenizer;`
`import java.util.concurrent.atomic.AtomicReference;`

`/**`
 `* Facade de services GWT pour l'application ART.`
 `*/`
`@DynatraceCustomService`
`public class ServiceFacadeImpl extends RemoteServiceServlet implements ServiceFacade {`

    `public static final String REF_ATB = "Ref Atb = {}";`

    `private static final long serialVersionUID = 775885630829741271L;`

    `private static final Logger LOGGER =`
            `LoggerFactory.getLogger(ServiceFacadeImpl.class);`

    `private static final String ERROR_INBOX =`
            `"Une erreur est survenue lors de l'affichage de la Boite de réception.";`

    `private static final String ERROR_CP =`
            `"Une erreur est survenue lors de la récupération des données du contrat primaire ";`

    `private static final String ERROR_THP =`
            `"Une erreur est survenue lors de la récupération des données du tiers ";`

    `private static final String ERROR_MAP_SMT =`
            `"Une erreur est survenue lors du mapping des SMT. ID = ";`

    `private static final String ERROR_HISTO_RES =`
            `"Une erreur est survenue lors de la récupération de l'historique de résidence. ID = ";`

    `private static final String ERROR_HISTO_RES_FOR =`
            `"Une erreur est survenue lors de la récupération de l'historique de résidence fiscale forcée  ID = ";`

    `private static final String ERROR_HISTO_TAX_RES =`
            `"Une erreur est survenue lors de la récupération de l'historique de résidence fiscale ID = ";`

    `private static final String ERROR_HISTO_TIE_US_PER =`
            `"Une erreur est survenue lors de la récupération de l'historique de domicile US ID = ";`

    `private static final String ERROR_ACCESS =`
            `"Une erreur est survenue lors de la vérification des accés.";`

    `private static final String ERROR_USERS_SER =`
            `"Une erreur est survenue lors de l'initialisation des employés SER.";`

    `private static final String ERROR_4EYES =`
            `"Une erreur est survenue lors de l'initialisation des employes SER.";`

    `private static final String ERROR_MAILBANK =`
            `"Une erreur est survenue lors de la récupération du courrier bancaire. ID = ";`

    `private static final String ERROR_MAILBANK_SMT =`
            `"Une erreur est survenue lors du mapping des SMT du courrier bancaire. ID = ";`

    `private static final String ERROR_VALIDATION =`
            `"Veuillez vérifier que toutes les valeurs obligatoires ont été saisies et correctes.";`

    `private static final String ERROR_CAST =`
            `"Une erreur est survenue lors du traitement de la SMT : ";`

    `private static final String ERROR_ROLES_THP =`
            `"Une erreur est survenue lors de la récupération des roles du Tiers. ID = ";`

    `private static final String ERROR_ROLES_CP =`
            `"Une erreur est survenue lors de la récupération des roles du CP. ID = ";`

    `private static final String ERROR_INIT_USER =`
            `"Une erreur est survenue lors de l'initialisation des données utilisateurs.";`

    `private static final String ERROR_MAILFORMAT =`
            `"Une erreur est survenue lors du formattage du courrier bancaire.";`

    `private static final boolean ACTIVE_IHUB_CASCADING = false;`

    `private static final String CACHE_SMT_TIE = "art.smtForTie";`
    `private static final String CACHE_SMT_CP = "art.smtForCp";`

    `/**`
     `* Snapshots atomiques afin qu'une requête ne voie jamais`
     `* un cache en cours de reconstruction.`
     `*/`
    `private final AtomicReference<Set<String>> employeSER =`
            `new AtomicReference<>(Collections.emptySet());`

    `private final AtomicReference<Set<Integer>> fourEyesSMT =`
            `new AtomicReference<>(Collections.emptySet());`

    `@Valid`
    `private final ArtCtgServiceFacade ctgFacade;`

    `private final RoleTellerAdvice roleTeller;`
    `private final CacheManager ehCacheManager;`

    `private final AuthorizedIHUBService authorizedIHUBService;`
    `private final ServicesContractManagement servicesContractManagement;`
    `private final CardsService cardsService;`

    `private final SmtMappingHelper smtMappingHelper;`

    `private Map<String, ClField> attMap;`
    `private Map<String, ClField> attMapPM;`

    `public ServiceFacadeImpl(`
            `ArtCtgServiceFacade ctgFacade,`
            `RoleTellerAdvice roleTeller,`
            `AuthorizedIHUBService authorizedIHUBService,`
            `ServicesContractManagement servicesContractManagement,`
            `CardsService cardsService,`
            `CacheManager ehCacheManager) {`

        `this.ctgFacade = ctgFacade;`
        `this.roleTeller = roleTeller;`
        `this.authorizedIHUBService = authorizedIHUBService;`
        `this.servicesContractManagement = servicesContractManagement;`
        `this.cardsService = cardsService;`
        `this.ehCacheManager = ehCacheManager;`

        `/*`
         `* Requiert un constructeur SmtMappingHelper(Supplier<Set<String>>).`
         `* Ainsi le helper lit toujours le snapshot courant.`
         `*/`
        `this.smtMappingHelper =`
                `new SmtMappingHelper(employeSER::get);`
    `}`

    `// ---------------------------------------------------------------------`
    `// Initialisation des caches locaux`
    `// ---------------------------------------------------------------------`

    `public void initEmployeSER() {`
        `try {`
            `List<EmployeSER> employees =`
                    `ctgFacade.getEmployeSER();`

            `Set<String> values =`
                    `new HashSet<>();`

            `if (CollectionUtils.isNotEmpty(employees)) {`
                `for (EmployeSER employee : employees) {`
                    `values.add(`
                            `employee.getCodeEmployeSER()`
                    `);`
                `}`
            `}`

            `employeSER.set(`
                    `Collections.unmodifiableSet(values)`
            `);`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.error(`
                    `ERROR_USERS_SER,`
                    `e`
            `);`
        `}`
    `}`

    `public void initFourEyesSMT() {`
        `try {`
            `List<FourEyesSMT> identifiers =`
                    `ctgFacade.getFourEyesSMT();`

            `Set<Integer> values =`
                    `new HashSet<>();`

            `if (CollectionUtils.isNotEmpty(identifiers)) {`
                `for (FourEyesSMT identifier : identifiers) {`
                    `values.add(`
                            `identifier.getIdentifiantFourEyes()`
                    `);`
                `}`
            `}`

            `fourEyesSMT.set(`
                    `Collections.unmodifiableSet(values)`
            `);`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.error(`
                    `ERROR_4EYES,`
                    `e`
            `);`
        `}`
    `}`

    `public void initCache() {`
        `initEmployeSER();`
        `initFourEyesSMT();`
    `}`

    `// ---------------------------------------------------------------------`
    `// Inbox`
    `// ---------------------------------------------------------------------`

    `@Override`
    `public PageData<SMTInbox, CtgResumptionKey<SMTResumption>> getInbox(`
            `@Valid SMTInput in,`
            `CtgResumptionKey<SMTResumption> resumptionKey)`
            `throws ArtException {`

        `try {`
            `resumptionKey.setMaxRecords(100);`

            `PageData<SMTInbox, CtgResumptionKey<SMTResumption>> page =`
                    `ctgFacade.getSMTForThirdParty(`
                            `in,`
                            `resumptionKey`
                    `);`

            `enrichInboxEntries(`
                    `page.getData()`
            `);`

            `return page;`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.error(`
                    `ERROR_INBOX,`
                    `e`
            `);`

            `throw new ArtException(`
                    `e.getErrorCode(),`
                    `e.getMessageCode()`
            `);`
        `}`
    `}`

    `private void enrichInboxEntries(`
            `List<SMTInbox> entries) {`

        `if (CollectionUtils.isEmpty(entries)) {`
            `return;`
        `}`

        `Set<Integer> fourEyesSnapshot =`
                `fourEyesSMT.get();`

        `for (SMTInbox smt : entries) {`
            `applyFourEyesFlag(`
                    `smt,`
                    `fourEyesSnapshot`
            `);`

            `enrichThirdPartyTooltip(smt);`
            `enrichPrimaryContractTooltip(smt);`
        `}`
    `}`

    `private void applyFourEyesFlag(`
            `SMTInbox smt,`
            `Set<Integer> fourEyesSnapshot) {`

        `if (fourEyesSnapshot.contains(`
                `smt.getNumeroIdentifiantTieSMT())`
                `|| fourEyesSnapshot.contains(`
                `smt.getNumeroIdentifiantCP())) {`

            `smt.setIsFourEyes(Boolean.TRUE);`
        `}`
    `}`

    `private void enrichThirdPartyTooltip(`
            `SMTInbox smt) {`

        `Integer idTie =`
                `smt.getNumeroIdentifiantTieSMT();`

        `if (idTie == null || idTie == 0) {`
            `return;`
        `}`

        `ResourceInput input =`
                `new ResourceInput();`

        `input.setIdTie(idTie);`

        `String owner =`
                `queryResourceOwner(input);`

        `if (owner != null) {`
            `smt.setNumeroIdentifiantTieTooltip(`
                    `owner`
            `);`
        `}`
    `}`

    `private void enrichPrimaryContractTooltip(`
            `SMTInbox smt) {`

        `Integer idCp =`
                `smt.getNumeroIdentifiantCP();`

        `if (idCp == null || idCp == 0) {`
            `return;`
        `}`

        `ResourceInput input =`
                `new ResourceInput();`

        `input.setIdCp(idCp);`

        `String owner =`
                `queryResourceOwner(input);`

        `if (owner != null) {`
            `smt.setNumeroIdentifiantCPTooltip(`
                    `owner`
            `);`
        `}`
    `}`

    `// ---------------------------------------------------------------------`
    `// Persistence / cache eviction`
    `// ---------------------------------------------------------------------`

    `@Override`
    `public void updateData(`
            `List<List<Serializable>> persistenceList,`
            `List<Integer> idsCp,`
            `Integer idTie)`
            `throws ArtException {`

        `try {`
            `LOGGER.info(`
                    `"updateData - entries : persistence list -> ({}), ids CP -> ({}), id Tier -> ({})",`
                    `persistenceList,`
                    `idsCp,`
                    `idTie`
            `);`

            `ctgFacade.persist(persistenceList);`

            `if (idsCp != null) {`
                `for (Integer id : idsCp) {`
                    `evictSmtCp(id);`
                `}`
            `}`

            `if (idTie != null && idTie > 0) {`
                `evictSmtTie(idTie);`
            `}`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.error(`
                    `e.toString(),`
                    `e`
            `);`

            `throw new ArtException(`
                    `e.getErrorCode(),`
                    `e.getMessageCode()`
            `);`

        `} catch (CtgSerializerException e) {`
            `LOGGER.error(`
                    `e.toString(),`
                    `e`
            `);`

            `throw new ArtException(`
                    `"-1",`
                    `ERROR_VALIDATION`
            `);`
        `}`
    `}`

    `public Boolean checkCumul(`
            `@Valid List<MatrixRole> updatedRoles,`
            `@Valid MatrixInputParameters params) {`

        `return roleTeller.filterRoles(`
                `updatedRoles,`
                `params`
        `);`
    `}`

    `// ---------------------------------------------------------------------`
    `// Ownership / resources`
    `// ---------------------------------------------------------------------`

    `@Override`
    `public String obtainThirdParty(int id) {`
        `ResourceInput input =`
                `new ResourceInput();`

        `input.setIdTie(id);`

        `return queryResourceOwner(input);`
    `}`

    `@Override`
    `public String obtainPrimaryContract(int id) {`
        `ResourceInput input =`
                `new ResourceInput();`

        `input.setIdCp(id);`

        `return queryResourceOwner(input);`
    `}`

    `private String queryResourceOwner(`
            `ResourceInput input) {`

        `try {`
            `ResourceInfo info =`
                    `ctgFacade.getResourceInfo(input);`

            `if (info == null) {`
                `return null;`
            `}`

            `String message =`
                    `info.getMessage();`

            `if (message != null`
                    `&& !message.trim().isEmpty()) {`

                `return message;`
            `}`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.warn(`
                    `"Impossible de récupérer le propriétaire de la ressource via ARTC5200",`
                    `e`
            `);`
        `}`

        `return null;`
    `}`

    `@Override`
    `public Boolean releaseThirdParty(`
            `int id,`
            `boolean emptyCache) {`

        `if (emptyCache) {`
            `evictSmtTie(id);`
        `}`

        `return Boolean.TRUE;`
    `}`

    `@Override`
    `public Boolean releasePrimaryContract(`
            `int id,`
            `boolean emptyCache) {`

        `if (emptyCache) {`
            `evictSmtCp(id);`
        `}`

        `return Boolean.TRUE;`
    `}`

    `@Override`
    `public Boolean releaseAll(`
            `String userId) {`

        `evictAllSmt();`

        `return Boolean.TRUE;`
    `}`

    `// ---------------------------------------------------------------------`
    `// ThirdParty PP`
    `// ---------------------------------------------------------------------`

    `@Override`
    `public ThirdPartyPP getThirdPartyDataPP(`
            `@Valid TieInput idTie)`
            `throws ArtException {`

        `try {`
            `return getThirdPartyDataPP(`
                    `idTie,`
                    `getSmtForTie(`
                            `idTie.getIdTiers()`
                    `)`
            `);`

        `} catch (CtgProgramExecutionException e) {`
            `throw new ArtException(`
                    `e.getErrorCode(),`
                    `e.getMessageCode()`
            `);`
        `}`
    `}`

    `public ThirdPartyPP getThirdPartyDataPP(`
            `@Valid TieInput idTie,`
            `@Valid List<SMTOutput> smtList)`
            `throws ArtException {`

        `try {`
            `ThirdPartyPP thirdParty =`
                    `ctgFacade.getThirdPartyPP(idTie);`

            `thirdParty.setOwner(`
                    `obtainThirdParty(`
                            `idTie.getIdTiers()`
                    `)`
            `);`

            `mapSmtToThirdPartyPP(`
                    `thirdParty,`
                    `smtList,`
                    `idTie.getIdTiers()`
            `);`

            `return thirdParty;`

        `} catch (CtgProgramExecutionException e) {`
            `throw new ArtException(`
                    `e.getErrorCode(),`
                    `e.getMessageCode()`
            `);`
        `}`
    `}`

    `private void mapSmtToThirdPartyPP(`
            `ThirdPartyPP thirdParty,`
            `List<SMTOutput> smtList,`
            `Integer idTiers) {`

        `if (CollectionUtils.isEmpty(smtList)) {`
            `return;`
        `}`

        `for (SMTOutput item : smtList) {`
            `try {`
                `mapSmtItemToThirdPartyPP(`
                        `thirdParty,`
                        `item`
                `);`

            `} catch (ReflectiveOperationException | IllegalArgumentException e) {`
                `LOGGER.error(`
                        `ERROR_MAP_SMT + idTiers,`
                        `e`
                `);`
            `}`
        `}`
    `}`

    `private void mapSmtItemToThirdPartyPP(`
            `ThirdPartyPP thirdParty,`
            `SMTOutput item)`
            `throws ReflectiveOperationException {`

        `String refAtb =`
                `item.getReferenceAttributSMT();`

        `if (refAtb == null) {`
            `return;`
        `}`

        `if (LOGGER.isDebugEnabled()) {`
            `LOGGER.debug(`
                    `REF_ATB,`
                    `refAtb`
            `);`
        `}`

        `ClField clField =`
                `resolveThirdPartySmtField(`
                        `item,`
                        `false`
                `);`

        `if (clField == null) {`
            `return;`
        `}`

        `updateThirdPartyPpSerState(`
                `thirdParty,`
                `item`
        `);`

        `if (refAtb.endsWith(".LGL")) {`
            `mapLegalAddressSmt(`
                    `thirdParty.getLglResidence(),`
                    `item,`
                    `clField`
            `);`

            `updateThirdPartyPpLegalAddressEssentialData(`
                    `thirdParty,`
                    `item`
            `);`

            `updateContainsSmt(`
                    `thirdParty,`
                    `item`
            `);`

            `return;`
        `}`

        `if (refAtb.endsWith(".CNT")) {`
            `mapThirdPartyPpContactAddressSmt(`
                    `thirdParty,`
                    `item,`
                    `clField`
            `);`

            `updateContainsSmt(`
                    `thirdParty,`
                    `item`
            `);`

            `return;`
        `}`

        `Object target =`
                `resolveThirdPartyPpTarget(`
                        `thirdParty,`
                        `clField`
                `);`

        `boolean applied =`
                `applySmtToTarget(`
                        `target,`
                        `item,`
                        `clField`
                `);`

        `if (!applied) {`
            `return;`
        `}`

        `if (target == thirdParty.getIdent()`
                `&& isSerSmt(item)) {`

            `thirdParty.getIdent()`
                    `.setContainsEssentialData(`
                            `Boolean.TRUE`
                    `);`
        `}`

        `updateContainsSmt(`
                `thirdParty,`
                `item`
        `);`
    `}`

    `private Object resolveThirdPartyPpTarget(`
            `ThirdPartyPP thirdParty,`
            `ClField clField) {`

        `Class<?> targetClass =`
                `clField.getCl();`

        `if (targetClass.equals(`
                `thirdParty.getClass())) {`
            `return thirdParty;`
        `}`

        `if (thirdParty.getIdent() != null`
                `&& targetClass.equals(`
                `thirdParty.getIdent().getClass())) {`

            `return thirdParty.getIdent();`
        `}`

        `if (thirdParty.getTieContact() != null`
                `&& targetClass.equals(`
                `thirdParty.getTieContact().getClass())) {`

            `return thirdParty.getTieContact();`
        `}`

        `if (thirdParty.getTieActivity() != null`
                `&& targetClass.equals(`
                `thirdParty.getTieActivity().getClass())) {`

            `return thirdParty.getTieActivity();`
        `}`

        `if (thirdParty.getTieTax() != null`
                `&& targetClass.equals(`
                `thirdParty.getTieTax().getClass())) {`

            `return thirdParty.getTieTax();`
        `}`

        `return null;`
    `}`

    `private void updateThirdPartyPpSerState(`
            `ThirdPartyPP thirdParty,`
            `SMTOutput item) {`

        `if (!isSerSmt(item)) {`
            `return;`
        `}`

        `if (!isValidatedSmt(item)) {`
            `thirdParty.setContainsSmtSER(`
                    `Boolean.TRUE`
            `);`
        `}`

        `item.setIsSER(Boolean.TRUE);`
    `}`

    `private void updateThirdPartyPpLegalAddressEssentialData(`
            `ThirdPartyPP thirdParty,`
            `SMTOutput item) {`

        `if (isSerSmt(item)) {`
            `thirdParty.getLglResidence()`
                    `.setContainsEssentialData(`
                            `Boolean.TRUE`
                    `);`
        `}`
    `}`

    `/**`
     `* Conserve volontairement le comportement historique particulier de .CNT :`
     `* valeur/modification sur cntAdress, validation/tooltip sur TieContact.`
     `*/`
    `private void mapThirdPartyPpContactAddressSmt(`
            `ThirdPartyPP thirdParty,`
            `SMTOutput item,`
            `ClField clField)`
            `throws ReflectiveOperationException {`

        `Object address =`
                `thirdParty.getTieContact()`
                        `.getCntAdress();`

        `Object metadataTarget =`
                `thirdParty.getTieContact();`

        `applySplitTargetSmt(`
                `address,`
                `metadataTarget,`
                `item,`
                `clField`
        `);`
    `}`

    `// ---------------------------------------------------------------------`
    `// ThirdParty PM`
    `// ---------------------------------------------------------------------`

    `@Override`
    `public ThirdPartyPM getThirdPartyDataPM(`
            `@Valid TieInput idTie)`
            `throws ArtException {`

        `try {`
            `return getThirdPartyDataPM(`
                    `idTie,`
                    `getSmtForTie(`
                            `idTie.getIdTiers()`
                    `)`
            `);`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.error(`
                    `ERROR_THP + "{}",`
                    `idTie.getIdTiers(),`
                    `e`
            `);`

            `throw new ArtException(`
                    `e.getErrorCode(),`
                    `e.getMessageCode()`
            `);`
        `}`
    `}`

    `public ThirdPartyPM getThirdPartyDataPM(`
            `@Valid TieInput idTie,`
            `@Valid List<SMTOutput> smtList)`
            `throws ArtException {`

        `try {`
            `ThirdPartyPM thirdParty =`
                    `ctgFacade.getThirdPartyPM(idTie);`

            `thirdParty.setOwner(`
                    `obtainThirdParty(`
                            `idTie.getIdTiers()`
                    `)`
            `);`

            `mapSmtToThirdPartyPM(`
                    `thirdParty,`
                    `smtList,`
                    `idTie.getIdTiers()`
            `);`

            `return thirdParty;`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.error(`
                    `ERROR_THP + "{}",`
                    `idTie.getIdTiers(),`
                    `e`
            `);`

            `throw new ArtException(`
                    `e.getErrorCode(),`
                    `e.getMessageCode()`
            `);`
        `}`
    `}`

    `private void mapSmtToThirdPartyPM(`
            `ThirdPartyPM thirdParty,`
            `List<SMTOutput> smtList,`
            `Integer idTiers) {`

        `if (CollectionUtils.isEmpty(smtList)) {`
            `return;`
        `}`

        `for (SMTOutput item : smtList) {`
            `try {`
                `mapSmtItemToThirdPartyPM(`
                        `thirdParty,`
                        `item`
                `);`

            `} catch (ReflectiveOperationException | IllegalArgumentException e) {`
                `LOGGER.error(`
                        `ERROR_MAP_SMT + idTiers,`
                        `e`
                `);`
            `}`
        `}`
    `}`

    `private void mapSmtItemToThirdPartyPM(`
            `ThirdPartyPM thirdParty,`
            `SMTOutput item)`
            `throws ReflectiveOperationException {`

        `String refAtb =`
                `item.getReferenceAttributSMT();`

        `if (refAtb == null) {`
            `return;`
        `}`

        `if (LOGGER.isDebugEnabled()) {`
            `LOGGER.debug(`
                    `REF_ATB,`
                    `refAtb`
            `);`
        `}`

        `ClField clField =`
                `resolveThirdPartySmtField(`
                        `item,`
                        `true`
                `);`

        `if (clField == null) {`
            `return;`
        `}`

        `updateThirdPartyPmSerState(`
                `thirdParty,`
                `item`
        `);`

        `if (refAtb.endsWith(".LGL")) {`
            `mapLegalAddressSmt(`
                    `thirdParty.getLglResidence(),`
                    `item,`
                    `clField`
            `);`

            `if (isSerSmt(item)) {`
                `thirdParty.getLglResidence()`
                        `.setContainsEssentialData(`
                                `Boolean.TRUE`
                        `);`
            `}`

            `updateContainsSmt(`
                    `thirdParty,`
                    `item`
            `);`

            `return;`
        `}`

        `if (refAtb.endsWith(".CNT")) {`
            `mapThirdPartyPmContactAddressSmt(`
                    `thirdParty,`
                    `item,`
                    `clField`
            `);`

            `updateContainsSmt(`
                    `thirdParty,`
                    `item`
            `);`

            `return;`
        `}`

        `Object target =`
                `resolveThirdPartyPmTarget(`
                        `thirdParty,`
                        `clField`
                `);`

        `boolean applied =`
                `applySmtToTarget(`
                        `target,`
                        `item,`
                        `clField`
                `);`

        `if (!applied) {`
            `return;`
        `}`

        `if (target == thirdParty.getIdent()`
                `&& isSerSmt(item)) {`

            `thirdParty.getIdent()`
                    `.setContainsEssentialData(`
                            `Boolean.TRUE`
                    `);`
        `}`

        `updateContainsSmt(`
                `thirdParty,`
                `item`
        `);`
    `}`

    `private Object resolveThirdPartyPmTarget(`
            `ThirdPartyPM thirdParty,`
            `ClField clField) {`

        `Class<?> targetClass =`
                `clField.getCl();`

        `if (targetClass.equals(`
                `thirdParty.getClass())) {`
            `return thirdParty;`
        `}`

        `if (thirdParty.getIdent() != null`
                `&& targetClass.equals(`
                `thirdParty.getIdent().getClass())) {`

            `return thirdParty.getIdent();`
        `}`

        `if (thirdParty.getTieContact() != null`
                `&& targetClass.equals(`
                `thirdParty.getTieContact().getClass())) {`

            `return thirdParty.getTieContact();`
        `}`

        `if (thirdParty.getTieActivity() != null`
                `&& targetClass.equals(`
                `thirdParty.getTieActivity().getClass())) {`

            `return thirdParty.getTieActivity();`
        `}`

        `if (thirdParty.getFatca() != null`
                `&& targetClass.equals(`
                `thirdParty.getFatca().getClass())) {`

            `return thirdParty.getFatca();`
        `}`

        `return null;`
    `}`

    `private void updateThirdPartyPmSerState(`
            `ThirdPartyPM thirdParty,`
            `SMTOutput item) {`

        `if (!isSerSmt(item)) {`
            `return;`
        `}`

        `if (!isValidatedSmt(item)) {`
            `thirdParty.setContainsSmtSER(`
                    `Boolean.TRUE`
            `);`
        `}`

        `item.setIsSER(Boolean.TRUE);`
    `}`

    `private void mapThirdPartyPmContactAddressSmt(`
            `ThirdPartyPM thirdParty,`
            `SMTOutput item,`
            `ClField clField)`
            `throws ReflectiveOperationException {`

        `Object address =`
                `thirdParty.getTieContact()`
                        `.getCntAdress();`

        `Object metadataTarget =`
                `thirdParty.getTieContact();`

        `applySplitTargetSmt(`
                `address,`
                `metadataTarget,`
                `item,`
                `clField`
        `);`
    `}`

    `// ---------------------------------------------------------------------`
    `// Primary contract`
    `// ---------------------------------------------------------------------`

    `@Override`
    `public PrimaryContract getPrimaryContract(`
            `@Valid PrimaryContractInput input)`
            `throws ArtException {`

        `try {`
            `PrimaryContract primaryContract =`
                    `ctgFacade.getPrimaryContract(`
                            `input`
                    `);`

            `primaryContract.setOwner(`
                    `obtainPrimaryContract(`
                            `input.getIdCp()`
                    `)`
            `);`

            `List<SMTOutput> smtList =`
                    `getSmtForPrimaryContract(`
                            `input.getIdCp()`
                    `);`

            `mapSmtToPrimaryContract(`
                    `primaryContract,`
                    `smtList,`
                    `input.getIdCp()`
            `);`

            `return primaryContract;`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.error(`
                    `ERROR_CP + "{}",`
                    `input.getIdCp(),`
                    `e`
            `);`

            `throw new ArtException(`
                    `e.getErrorCode(),`
                    `e.getMessageCode()`
            `);`
        `}`
    `}`

    `private void mapSmtToPrimaryContract(`
            `PrimaryContract primaryContract,`
            `List<SMTOutput> smtList,`
            `Integer idCp) {`

        `if (CollectionUtils.isEmpty(smtList)) {`
            `return;`
        `}`

        `for (SMTOutput item : smtList) {`
            `try {`
                `mapSmtItemToPrimaryContract(`
                        `primaryContract,`
                        `item`
                `);`

            `} catch (ReflectiveOperationException | IllegalArgumentException e) {`
                `LOGGER.error(`
                        `ERROR_MAP_SMT + idCp,`
                        `e`
                `);`
            `}`
        `}`
    `}`

    `private void mapSmtItemToPrimaryContract(`
            `PrimaryContract primaryContract,`
            `SMTOutput item)`
            `throws ReflectiveOperationException {`

        `String refAtb =`
                `item.getReferenceAttributSMT();`

        `if (refAtb == null) {`
            `return;`
        `}`

        `if (LOGGER.isDebugEnabled()) {`
            `LOGGER.debug(`
                    `REF_ATB,`
                    `refAtb`
            `);`
        `}`

        `ClField clField =`
                `resolveStandardSmtField(`
                        `item,`
                        `false`
                `);`

        `boolean applied =`
                `applySmtToTarget(`
                        `primaryContract,`
                        `item,`
                        `clField`
                `);`

        `if (applied`
                `&& !isValidatedSmt(item)) {`

            `primaryContract.setContainsSmt(`
                    `Boolean.TRUE`
            `);`
        `}`
    `}`

    `// ---------------------------------------------------------------------`
    `// SMT cache`
    `// ---------------------------------------------------------------------`

    `@SuppressWarnings("unchecked")`
    `private List<SMTOutput> getSmtForPrimaryContract(`
            `Integer idCp) {`

        `net.sf.ehcache.Ehcache cache =`
                `ehCacheManager.getEhcache(`
                        `CACHE_SMT_CP`
                `);`

        `if (cache != null) {`
            `net.sf.ehcache.Element cached =`
                    `cache.get(idCp);`

            `if (cached != null) {`
                `return (List<SMTOutput>)`
                        `cached.getObjectValue();`
            `}`
        `}`

        `SMTInput input =`
                `new SMTInput();`

        `input.setFiltre(Boolean.FALSE);`
        `input.setNumeroIdentifiantTieSMT(-1);`
        `input.setIdentifiantCP(idCp);`
        `input.setCodeCentreTeneurCompte("");`
        `input.setNom("");`
        `input.setPrenom("");`
        `input.setTypePersonne("");`

        `List<SMTOutput> output =`
                `ctgFacade.getSMT(input);`

        `List<SMTOutput> result =`
                `CollectionUtils.isEmpty(output)`
                        `? null`
                        `: output;`

        `if (cache != null) {`
            `cache.put(`
                    `new net.sf.ehcache.Element(`
                            `idCp,`
                            `result`
                    `)`
            `);`
        `}`

        `return result;`
    `}`

    `@SuppressWarnings("unchecked")`
    `private List<SMTOutput> getSmtForTie(`
            `Integer idTiers) {`

        `net.sf.ehcache.Ehcache cache =`
                `ehCacheManager.getEhcache(`
                        `CACHE_SMT_TIE`
                `);`

        `if (cache != null) {`
            `net.sf.ehcache.Element cached =`
                    `cache.get(idTiers);`

            `if (cached != null) {`
                `return (List<SMTOutput>)`
                        `cached.getObjectValue();`
            `}`
        `}`

        `SMTInput input =`
                `new SMTInput();`

        `input.setFiltre(Boolean.FALSE);`
        `input.setNumeroIdentifiantTieSMT(idTiers);`
        `input.setIdentifiantCP(-1);`
        `input.setCodeCentreTeneurCompte("");`
        `input.setNom("");`
        `input.setPrenom("");`
        `input.setTypePersonne("");`

        `List<SMTOutput> output =`
                `ctgFacade.getSMT(input);`

        `List<SMTOutput> result =`
                `CollectionUtils.isEmpty(output)`
                        `? null`
                        `: output;`

        `if (cache != null) {`
            `cache.put(`
                    `new net.sf.ehcache.Element(`
                            `idTiers,`
                            `result`
                    `)`
            `);`
        `}`

        `return result;`
    `}`

    `private void evictSmtTie(`
            `Integer idTiers) {`

        `net.sf.ehcache.Ehcache cache =`
                `ehCacheManager.getEhcache(`
                        `CACHE_SMT_TIE`
                `);`

        `if (cache != null) {`
            `cache.remove(idTiers);`
        `}`
    `}`

    `private void evictSmtCp(`
            `Integer idCp) {`

        `net.sf.ehcache.Ehcache cache =`
                `ehCacheManager.getEhcache(`
                        `CACHE_SMT_CP`
                `);`

        `if (cache != null) {`
            `cache.remove(idCp);`
        `}`
    `}`

    `private void evictAllSmt() {`
        `net.sf.ehcache.Ehcache cacheTie =`
                `ehCacheManager.getEhcache(`
                        `CACHE_SMT_TIE`
                `);`

        `if (cacheTie != null) {`
            `cacheTie.removeAll();`
        `}`

        `net.sf.ehcache.Ehcache cacheCp =`
                `ehCacheManager.getEhcache(`
                        `CACHE_SMT_CP`
                `);`

        `if (cacheCp != null) {`
            `cacheCp.removeAll();`
        `}`
    `}`

    `// ---------------------------------------------------------------------`
    `// Generic SMT mapping helpers`
    `// ---------------------------------------------------------------------`

    `private boolean applySmtToTarget(`
            `Object target,`
            `SMTOutput item,`
            `ClField clField)`
            `throws ReflectiveOperationException {`

        `if (!canApplySmtToTarget(`
                `target,`
                `clField)) {`

            `return false;`
        `}`

        `Field field =`
                `clField.getF();`

        `Field modifiedField =`
                `clField.getCl()`
                        `.getDeclaredField(`
                                `field.getName()`
                                        `+ StringHelper.MODIFIED`
                        `);`

        `Field validationField =`
                `clField.getCl()`
                        `.getDeclaredField(`
                                `field.getName()`
                                        `+ StringHelper.VALIDATION`
                        `);`

        `Field tooltipField =`
                `clField.getCl()`
                        `.getDeclaredField(`
                                `field.getName()`
                                        `+ StringHelper.TOOLTIP`
                        `);`

        `boolean fieldAccessible =`
                `field.isAccessible();`

        `boolean modifiedAccessible =`
                `modifiedField.isAccessible();`

        `boolean validationAccessible =`
                `validationField.isAccessible();`

        `boolean tooltipAccessible =`
                `tooltipField.isAccessible();`

        `try {`
            `field.setAccessible(true);`
            `modifiedField.setAccessible(true);`
            `validationField.setAccessible(true);`
            `tooltipField.setAccessible(true);`

            `Object currentValue =`
                    `field.get(target);`

            `if (currentValue != null) {`
                `modifiedField.set(`
                        `target,`
                        `currentValue`
                `);`
            `}`

            `field.set(`
                    `target,`
                    `cast(`
                            `item.getLibelleAncienneValeurSMT(),`
                            `field`
                    `)`
            `);`

            `validationField.set(`
                    `target,`
                    `isValidatedSmt(item)`
            `);`

            `tooltipField.set(`
                    `target,`
                    `item`
            `);`

            `return true;`

        `} finally {`
            `field.setAccessible(`
                    `fieldAccessible`
            `);`

            `modifiedField.setAccessible(`
                    `modifiedAccessible`
            `);`

            `validationField.setAccessible(`
                    `validationAccessible`
            `);`

            `tooltipField.setAccessible(`
                    `tooltipAccessible`
            `);`
        `}`
    `}`

    `/**`
     `* Variante conservant le comportement historique CNT :`
     `* champ et modified sur un objet, validation et tooltip sur l'autre.`
     `*/`
    `private void applySplitTargetSmt(`
            `Object valueTarget,`
            `Object metadataTarget,`
            `SMTOutput item,`
            `ClField clField)`
            `throws ReflectiveOperationException {`

        `if (valueTarget == null`
                `|| metadataTarget == null`
                `|| clField == null) {`
            `return;`
        `}`

        `Field field =`
                `clField.getF();`

        `Field modifiedField =`
                `clField.getCl()`
                        `.getDeclaredField(`
                                `field.getName()`
                                        `+ StringHelper.MODIFIED`
                        `);`

        `Field validationField =`
                `clField.getCl()`
                        `.getDeclaredField(`
                                `field.getName()`
                                        `+ StringHelper.VALIDATION`
                        `);`

        `Field tooltipField =`
                `clField.getCl()`
                        `.getDeclaredField(`
                                `field.getName()`
                                        `+ StringHelper.TOOLTIP`
                        `);`

        `boolean fieldAccessible =`
                `field.isAccessible();`

        `boolean modifiedAccessible =`
                `modifiedField.isAccessible();`

        `boolean validationAccessible =`
                `validationField.isAccessible();`

        `boolean tooltipAccessible =`
                `tooltipField.isAccessible();`

        `try {`
            `field.setAccessible(true);`
            `modifiedField.setAccessible(true);`
            `validationField.setAccessible(true);`
            `tooltipField.setAccessible(true);`

            `Object currentValue =`
                    `field.get(valueTarget);`

            `if (currentValue != null) {`
                `modifiedField.set(`
                        `valueTarget,`
                        `currentValue`
                `);`
            `}`

            `field.set(`
                    `valueTarget,`
                    `cast(`
                            `item.getLibelleAncienneValeurSMT(),`
                            `field`
                    `)`
            `);`

            `/*`
             `* Volontairement fidèle à l'ancien code.`
             `*/`
            `validationField.set(`
                    `metadataTarget,`
                    `isValidatedSmt(item)`
            `);`

            `tooltipField.set(`
                    `metadataTarget,`
                    `item`
            `);`

        `} finally {`
            `field.setAccessible(`
                    `fieldAccessible`
            `);`

            `modifiedField.setAccessible(`
                    `modifiedAccessible`
            `);`

            `validationField.setAccessible(`
                    `validationAccessible`
            `);`

            `tooltipField.setAccessible(`
                    `tooltipAccessible`
            `);`
        `}`
    `}`

    `private void mapLegalAddressSmt(`
            `Object legalAddress,`
            `SMTOutput item,`
            `ClField clField)`
            `throws ReflectiveOperationException {`

        `applySmtToTarget(`
                `legalAddress,`
                `item,`
                `clField`
        `);`
    `}`

    `private boolean canApplySmtToTarget(`
            `Object target,`
            `ClField clField) {`

        `return target != null`
                `&& clField != null`
                `&& clField.getCl()`
                `.equals(target.getClass());`
    `}`

    `private boolean isValidatedSmt(`
            `SMTOutput item) {`

        `return SmtState.VALI`
                `.getCode()`
                `.equals(`
                        `item.getCodeEtatSMT()`
                `);`
    `}`

    `private boolean isSerSmt(`
            `SMTOutput item) {`

        `return employeSER.get()`
                `.contains(`
                        `item.getUtilisateurSer()`
                `);`
    `}`

    `private void updateContainsSmt(`
            `ThirdPartyPP thirdParty,`
            `SMTOutput item) {`

        `if (!isValidatedSmt(item)`
                `&& Boolean.FALSE.equals(`
                `thirdParty.getContainsSmt())) {`

            `thirdParty.setContainsSmt(`
                    `Boolean.TRUE`
            `);`
        `}`
    `}`

    `private void updateContainsSmt(`
            `ThirdPartyPM thirdParty,`
            `SMTOutput item) {`

        `if (!isValidatedSmt(item)`
                `&& Boolean.FALSE.equals(`
                `thirdParty.getContainsSmt())) {`

            `thirdParty.setContainsSmt(`
                    `Boolean.TRUE`
            `);`
        `}`
    `}`

    `private ClField resolveStandardSmtField(`
            `SMTOutput item,`
            `boolean isPM) {`

        `String refAtb =`
                `item.getReferenceAttributSMT();`

        `if (refAtb == null) {`
            `return null;`
        `}`

        `return getField(`
                `refAtb,`
                `isPM`
        `);`
    `}`

    `private ClField resolveThirdPartySmtField(`
            `SMTOutput item,`
            `boolean isPM) {`

        `String refAtb =`
                `item.getReferenceAttributSMT();`

        `if (refAtb == null) {`
            `return null;`
        `}`

        `if (refAtb.endsWith(".LGL")`
                `|| refAtb.endsWith(".CNT")) {`

            `int separatorIndex =`
                    `refAtb.indexOf('.');`

            `if (separatorIndex > 0) {`
                `refAtb =`
                        `refAtb.substring(`
                                `0,`
                                `separatorIndex`
                        `);`
            `}`
        `}`

        `return getField(`
                `refAtb,`
                `isPM`
        `);`
    `}`

    `private ClField resolveMailAddressSmtField(`
            `SMTOutput item) {`

        `String refAtb =`
                `item.getReferenceAttributSMT();`

        `if (refAtb == null) {`
            `return null;`
        `}`

        `if (refAtb.endsWith(".COU")) {`
            `int separatorIndex =`
                    `refAtb.indexOf('.');`

            `if (separatorIndex > 0) {`
                `refAtb =`
                        `refAtb.substring(`
                                `0,`
                                `separatorIndex`
                        `);`
            `}`
        `}`

        `return getField(`
                `refAtb,`
                `Boolean.FALSE`
        `);`
    `}`

    `private boolean matchesReference(`
            `SMTOutput item,`
            `String reference) {`

        `return reference != null`
                `&& reference.equals(`
                `item.getReferenceTechniqueSMT()`
        `);`
    `}`

    `// ---------------------------------------------------------------------`
    `// Cast`
    `// ---------------------------------------------------------------------`

    `private Object cast(`
            `String value,`
            `Field field) {`

        `if (value == null) {`
            `return null;`
        `}`

        `Class<?> type =`
                `field.getType();`

        `int maxLength = 0;`

        `Size sizeAnnotation =`
                `field.getAnnotation(`
                        `Size.class`
                `);`

        `if (sizeAnnotation != null) {`
            `maxLength =`
                    `sizeAnnotation.max();`
        `}`

        `try {`
            `if (String.class.equals(type)) {`
                `String result =`
                        `maxLength > 0`
                                `&& value.length() > maxLength`
                                `? value.substring(`
                                `0,`
                                `maxLength`
                        `)`
                                `: value;`

                `return "0000".equals(result)`
                        `? null`
                        `: result;`
            `}`

            `if (Boolean.class.equals(type)) {`
                `return Boolean.parseBoolean(`
                        `value`
                `);`
            `}`

            `if (Integer.class.equals(type)) {`
                `return Integer.parseInt(`
                        `value`
                `);`
            `}`

            `if (LocalDate.class.equals(type)) {`
                `return castLocalDate(value);`
            `}`

        `} catch (NumberFormatException`
                 `| IllegalArgumentException e) {`

            `LOGGER.error(`
                    `ERROR_CAST + value,`
                    `e`
            `);`
        `}`

        `return null;`
    `}`

    `private LocalDate castLocalDate(`
            `String value) {`

        `if ("01.01.0001".equals(value)`
                `|| value.length() == 1`
                `|| value.isEmpty()) {`

            `return null;`
        `}`

        `if (!value.contains(".")) {`
            `return new LocalDate(value);`
        `}`

        `String[] date =`
                `value.split("\\.");`

        `return new LocalDate(`
                `Integer.parseInt(date[2]),`
                `Integer.parseInt(date[1]),`
                `Integer.parseInt(date[0])`
        `);`
    `}`

    `// ---------------------------------------------------------------------`
    `// Field mapping`
    `// ---------------------------------------------------------------------`

    `private void addField(`
            `Class<?> clazz,`
            `Map<String, ClField> map) {`

        `for (Field field : clazz.getDeclaredFields()) {`
            `MappingSmt annotation =`
                    `field.getAnnotation(`
                            `MappingSmt.class`
                    `);`

            `if (annotation != null) {`
                `ClField clField =`
                        `new ClField(`
                                `clazz,`
                                `field`
                        `);`

                `map.put(`
                        `annotation.value(),`
                        `clField`
                `);`

                `continue;`
            `}`

            `Dto dtoAnnotation =`
                    `field.getType()`
                            `.getAnnotation(`
                                    `Dto.class`
                            `);`

            `if (dtoAnnotation != null) {`
                `addField(`
                        `field.getType(),`
                        `map`
                `);`
            `}`
        `}`
    `}`

    `public ClField getField(`
            `String rfAtb,`
            `Boolean isPM) {`

        `initializeStandardFieldMap();`
        `initializePmFieldMap();`

        `ClField pmField =`
                `attMapPM.get(rfAtb);`

        `if (Boolean.TRUE.equals(isPM)`
                `&& pmField != null) {`

            `return pmField;`
        `}`

        `return attMap.get(rfAtb);`
    `}`

    `private void initializeStandardFieldMap() {`
        `if (attMap != null) {`
            `return;`
        `}`

        `attMap =`
                `new HashMap<>();`

        `Class<?>[] classes = {`
                `PrimaryContract.class,`
                `ThirdPartyPP.class,`
                `MailAddressBank.class,`
                `Role.class,`
                `TieTaxRts.class,`
                `TieUSPerson.class,`
                `TieTaxResidence.class,`
                `ConsolidationReglementaireDTO.class,`
                `FatcaSignaletiquePMDTO.class,`
                `FatcaStatusTiersDTO.class,`
                `StatutReglementaireDTO.class`
        `};`

        `for (Class<?> clazz : classes) {`
            `addDeclaredFields(`
                    `clazz,`
                    `attMap`
            `);`
        `}`
    `}`

    `private void initializePmFieldMap() {`
        `if (attMapPM != null) {`
            `return;`
        `}`

        `attMapPM =`
                `new HashMap<>();`

        `addDeclaredFields(`
                `ThirdPartyPM.class,`
                `attMapPM`
        `);`
    `}`

    `private void addDeclaredFields(`
            `Class<?> clazz,`
            `Map<String, ClField> map) {`

        `for (Field field : clazz.getDeclaredFields()) {`
            `MappingSmt annotation =`
                    `field.getAnnotation(`
                            `MappingSmt.class`
                    `);`

            `if (annotation != null) {`
                `addMappingTokens(`
                        `clazz,`
                        `field,`
                        `annotation,`
                        `map`
                `);`

                `continue;`
            `}`

            `Dto dtoAnnotation =`
                    `field.getType()`
                            `.getAnnotation(`
                                    `Dto.class`
                            `);`

            `if (dtoAnnotation != null) {`
                `addField(`
                        `field.getType(),`
                        `map`
                `);`
            `}`
        `}`
    `}`

    `private void addMappingTokens(`
            `Class<?> clazz,`
            `Field field,`
            `MappingSmt annotation,`
            `Map<String, ClField> map) {`

        `ClField clField =`
                `new ClField(`
                        `clazz,`
                        `field`
                `);`

        `StringTokenizer tokenizer =`
                `new StringTokenizer(`
                        `annotation.value(),`
                        `";"`
                `);`

        `while (tokenizer.hasMoreTokens()) {`
            `map.put(`
                    `tokenizer.nextToken(),`
                    `clField`
            `);`
        `}`
    `}`

    `// ---------------------------------------------------------------------`
    `// Connected user`
    `// ---------------------------------------------------------------------`

    `@Override`
    `public User getConnectedUserInfo(int id) {`
        `if (employeSER.get().isEmpty()) {`
            `initEmployeSER();`
        `}`

        `if (fourEyesSMT.get().isEmpty()) {`
            `initFourEyesSMT();`
        `}`

        `try {`
            `return new User(`
                    `SecurityManager`
                            `.getUser()`
                            `.toUpperCase()`
            `);`

        `} catch (SecurityException e) {`
            `LOGGER.error(`
                    `ERROR_INIT_USER,`
                    `e`
            `);`

            `return null;`
        `}`
    `}`

    `// ---------------------------------------------------------------------`
    `// Roles - Third Party`
    `// ---------------------------------------------------------------------`

    `@Override`
    `public PageData<Role, CtgResumptionKey<RoleResumption>>`
    `getRolesForThirdParty(`
            `@Valid TieInput in,`
            `@Valid CtgResumptionKey<RoleResumption> resumptionKey)`
            `throws ArtException {`

        `return getRolesForThirdPartyByState(`
                `in,`
                `resumptionKey,`
                `null`
        `);`
    `}`

    `@Override`
    `public PageData<Role, CtgResumptionKey<RoleResumption>>`
    `getRolesForThirdPartyByState(`
            `@Valid final TieInput in,`
            `@Valid CtgResumptionKey<RoleResumption> resumptionKeyClient,`
            `List<String> state)`
            `throws ArtException {`

        `try {`
            `CtgResumptionKey<RoleResumption> resumptionKey =`
                    `createRoleResumptionKey();`

            `List<Role> roles =`
                    `loadRolesForThirdParty(`
                            `in,`
                            `resumptionKey`
                    `);`

            `normalizeThirdPartyRoles(roles);`

            `List<Role> orderedRoles =`
                    `orderRolesByState(roles);`

            `mapSmtForThirdPartyRoles(`
                    `orderedRoles,`
                    `in.getIdTiers()`
            `);`

            `List<Role> filteredRoles =`
                    `filterRoles(`
                            `orderedRoles,`
                            `state,`
                            `null`
                    `);`

            `return new PageData<>(`
                    `new ArrayList<>(`
                            `filteredRoles`
                    `),`
                    `resumptionKey,`
                    `false`
            `);`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.error(`
                    `e.toString(),`
                    `e`
            `);`

            `throw new ArtException(`
                    `e.getErrorCode(),`
                    `e.getMessageCode()`
            `);`
        `}`
    `}`

    `private List<Role> loadRolesForThirdParty(`
            `final TieInput input,`
            `CtgResumptionKey<RoleResumption> resumptionKey) {`

        `return PageData.readFully(`
                `new PageDataFetcher<Role, CtgResumptionKey<RoleResumption>>() {`
                    `@Override`
                    `public PageData<Role, CtgResumptionKey<RoleResumption>> nextPage(`
                            `@Valid CtgResumptionKey<RoleResumption> key) {`

                        `return ctgFacade`
                                `.getRolesForThirdParty(`
                                        `input,`
                                        `key`
                                `);`
                    `}`
                `},`
                `resumptionKey`
        `);`
    `}`

    `private void normalizeThirdPartyRoles(`
            `List<Role> roles) {`

        `for (Role role : roles) {`
            `if ("0028".equals(`
                    `role.getRoleIdentifier())`
                    `&& "0002".equals(`
                    `role.getPersonType())) {`

                `role.setRoleIdentifier("0050");`
                `role.setState(State.read);`
            `}`
        `}`
    `}`

    `private void mapSmtForThirdPartyRoles(`
            `List<Role> roles,`
            `Integer idTiers) {`

        `if (CollectionUtils.isEmpty(roles)) {`
            `return;`
        `}`

        `List<SMTOutput> smtList =`
                `getSmtForTie(idTiers);`

        `if (CollectionUtils.isEmpty(smtList)) {`
            `return;`
        `}`

        `for (Role role : roles) {`
            `mapSmtForThirdPartyRole(`
                    `role,`
                    `smtList`
            `);`
        `}`
    `}`

    `private void mapSmtForThirdPartyRole(`
            `Role role,`
            `List<SMTOutput> smtList) {`

        `if (!shouldMapSmtForThirdPartyRole(`
                `role)) {`

            `return;`
        `}`

        `for (SMTOutput item : smtList) {`
            `if (!matchesThirdPartyRole(`
                    `item,`
                    `role)) {`

                `continue;`
            `}`

            `try {`
                `applySmtToRole(`
                        `role,`
                        `item,`
                        `false`
                `);`

            `} catch (ReflectiveOperationException | IllegalArgumentException e) {`
                `LOGGER.error(`
                        `ERROR_MAP_SMT`
                                `+ role.getIdRacine(),`
                        `e`
                `);`
            `}`
        `}`
    `}`

    `private boolean shouldMapSmtForThirdPartyRole(`
            `Role role) {`

        `String state =`
                `role.getRoleState();`

        `return role.getIdTiers2() != null`
                `&& !RoleState.SUPD`
                `.getCode()`
                `.equals(state)`
                `&& !RoleState.SUPP`
                `.getCode()`
                `.equals(state);`
    `}`

    `private boolean matchesThirdPartyRole(`
            `SMTOutput item,`
            `Role role) {`

        `if (item.getReferenceAttributSMT() == null) {`
            `return false;`
        `}`

        `String refTech =`
                `item.getReferenceTechniqueSMT();`

        `return refTech != null`
                `&& (refTech.equals(`
                `role.getRfRole())`
                `|| refTech.equals(`
                `"0" + role.getIdTiers2()));`
    `}`

    `// ---------------------------------------------------------------------`
    `// Roles - Primary Contract`
    `// ---------------------------------------------------------------------`

    `@Override`
    `public PageData<Role, CtgResumptionKey<RoleResumption>>`
    `getRolesForPrimaryContract(`
            `@Valid PrimaryContractInput in,`
            `@Valid CtgResumptionKey<RoleResumption> resumptionKey)`
            `throws ArtException {`

        `return getRolesForPrimaryContractByState(`
                `in,`
                `resumptionKey,`
                `null`
        `);`
    `}`

    `@Override`
    `public PageData<Role, CtgResumptionKey<RoleResumption>>`
    `getRolesForPrimaryContractByState(`
            `@Valid PrimaryContractInput in,`
            `@Valid CtgResumptionKey<RoleResumption> resumptionKey,`
            `List<String> state)`
            `throws ArtException {`

        `return getRolesForPrimaryContractByStateAndType(`
                `in,`
                `resumptionKey,`
                `state,`
                `null`
        `);`
    `}`

    `@Override`
    `public PageData<Role, CtgResumptionKey<RoleResumption>>`
    `getRolesForPrimaryContractByStateAndType(`
            `@Valid final PrimaryContractInput in,`
            `@Valid CtgResumptionKey<RoleResumption> resumptionKeyClient,`
            `List<String> state,`
            `List<String> type)`
            `throws ArtException {`

        `try {`
            `CtgResumptionKey<RoleResumption> resumptionKey =`
                    `createRoleResumptionKey();`

            `List<Role> loadedRoles =`
                    `loadRolesForPrimaryContract(`
                            `in,`
                            `resumptionKey`
                    `);`

            `List<Role> uniqueRoles =`
                    `removeDuplicateRoles(`
                            `loadedRoles`
                    `);`

            `normalizePrimaryContractRoles(`
                    `uniqueRoles`
            `);`

            `List<Role> orderedRoles =`
                    `orderRolesByState(`
                            `uniqueRoles`
                    `);`

            `mapSmtForPrimaryContractRoles(`
                    `orderedRoles`
            `);`

            `applyIhubRules(`
                    `orderedRoles,`
                    `in.getIdCp()`
            `);`

            `manageAlertBloccageRole(`
                    `orderedRoles`
            `);`

            `List<Role> filteredRoles =`
                    `filterRoles(`
                            `orderedRoles,`
                            `state,`
                            `type`
                    `);`

            `return new PageData<>(`
                    `new ArrayList<>(`
                            `filteredRoles`
                    `),`
                    `resumptionKey,`
                    `false`
            `);`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.error(`
                    `e.toString(),`
                    `e`
            `);`

            `throw new ArtException(`
                    `e.getErrorCode(),`
                    `e.getMessageCode()`
            `);`
        `}`
    `}`

    `private CtgResumptionKey<RoleResumption>`
    `createRoleResumptionKey() {`

        `RoleResumption roleResumption =`
                `new RoleResumption();`

        `CtgResumptionKey<RoleResumption> resumptionKey =`
                `new CtgResumptionKey<>();`

        `resumptionKey.setResumptionKey(`
                `roleResumption`
        `);`

        `resumptionKey.setMaxRecords(999);`

        `return resumptionKey;`
    `}`

    `private List<Role> loadRolesForPrimaryContract(`
            `final PrimaryContractInput input,`
            `CtgResumptionKey<RoleResumption> resumptionKey) {`

        `return PageData.readFully(`
                `new PageDataFetcher<Role, CtgResumptionKey<RoleResumption>>() {`
                    `@Override`
                    `public PageData<Role, CtgResumptionKey<RoleResumption>> nextPage(`
                            `@Valid CtgResumptionKey<RoleResumption> key) {`

                        `return ctgFacade`
                                `.getRolesForPrimaryContract(`
                                        `input,`
                                        `key`
                                `);`
                    `}`
                `},`
                `resumptionKey`
        `);`
    `}`

    `private List<Role> removeDuplicateRoles(`
            `List<Role> roles) {`

        `List<Role> result =`
                `new ArrayList<>();`

        `for (Role role : roles) {`
            `if (!equalsForRoles(`
                    `role,`
                    `result)) {`

                `result.add(role);`
            `}`
        `}`

        `return result;`
    `}`

    `private void normalizePrimaryContractRoles(`
            `List<Role> roles) {`

        `for (Role role : roles) {`
            `if (Identifier.BECO`
                    `.getCode()`
                    `.equals(`
                            `role.getRoleIdentifier())`
                    `&& Type.PM`
                    `.getCode()`
                    `.equals(`
                            `role.getPersonType())) {`

                `role.setRoleIdentifier(`
                        `Identifier.ACTIONNAIRE`
                                `.getCode()`
                `);`

                `role.setState(State.read);`
            `}`
        `}`
    `}`

    `private List<Role> orderRolesByState(`
            `List<Role> roles) {`

        `List<Role> rolesToActivate =`
                `new ArrayList<>();`

        `List<Role> activeRoles =`
                `new ArrayList<>();`

        `List<Role> inactiveRoles =`
                `new ArrayList<>();`

        `for (Role role : roles) {`
            `String roleState =`
                    `role.getRoleState();`

            `if (RoleState.ENCOURS`
                    `.getCode()`
                    `.equals(roleState)) {`

                `rolesToActivate.add(role);`

            `} else if (RoleState.ACTIF`
                    `.getCode()`
                    `.equals(roleState)) {`

                `activeRoles.add(role);`

            `} else {`
                `inactiveRoles.add(role);`
            `}`
        `}`

        `List<Role> result =`
                `new ArrayList<>(`
                        `roles.size()`
                `);`

        `result.addAll(`
                `rolesToActivate`
        `);`

        `result.addAll(`
                `activeRoles`
        `);`

        `result.addAll(`
                `inactiveRoles`
        `);`

        `return result;`
    `}`

    `private void mapSmtForPrimaryContractRoles(`
            `List<Role> roles) {`

        `if (CollectionUtils.isEmpty(roles)) {`
            `return;`
        `}`

        `for (Role role : roles) {`
            `mapSmtForPrimaryContractRole(`
                    `role`
            `);`
        `}`
    `}`

    `private void mapSmtForPrimaryContractRole(`
            `Role role) {`

        `if (!shouldMapSmtForPrimaryContractRole(`
                `role)) {`

            `return;`
        `}`

        `List<SMTOutput> smtList =`
                `getSmtForPrimaryContract(`
                        `role.getIdRacine()`
                `);`

        `if (CollectionUtils.isEmpty(smtList)) {`
            `return;`
        `}`

        `for (SMTOutput item : smtList) {`
            `if (!matchesPrimaryContractRole(`
                    `item,`
                    `role)) {`

                `continue;`
            `}`

            `try {`
                `applySmtToRole(`
                        `role,`
                        `item,`
                        `true`
                `);`

            `} catch (ReflectiveOperationException | IllegalArgumentException e) {`
                `LOGGER.error(`
                        `ERROR_MAP_SMT`
                                `+ role.getIdRacine(),`
                        `e`
                `);`
            `}`
        `}`
    `}`

    `private boolean shouldMapSmtForPrimaryContractRole(`
            `Role role) {`

        `String state =`
                `role.getRoleState();`

        `return role.getIdTiers2() == null`
                `&& !RoleState.SUPD`
                `.getCode()`
                `.equals(state)`
                `&& !RoleState.SUPP`
                `.getCode()`
                `.equals(state);`
    `}`

    `private boolean matchesPrimaryContractRole(`
            `SMTOutput item,`
            `Role role) {`

        `if (item.getReferenceAttributSMT() == null) {`
            `return false;`
        `}`

        `String refTech =`
                `item.getReferenceTechniqueSMT();`

        `return refTech != null`
                `&& refTech.equals(`
                `role.getRfRole()`
        `);`
    `}`

    `/**`
     `* Le boolean ici reste volontairement interne au mapping des rôles :`
     `* les rôles CP doivent ignorer une SMT si un tooltip est déjà présent.`
     `*/`
    `private void applySmtToRole(`
            `Role role,`
            `SMTOutput item,`
            `boolean preserveExistingTooltip)`
            `throws ReflectiveOperationException {`

        `ClField clField =`
                `resolveStandardSmtField(`
                        `item,`
                        `false`
                `);`

        `if (!canApplySmtToTarget(`
                `role,`
                `clField)) {`

            `return;`
        `}`

        `if (preserveExistingTooltip`
                `&& hasSmtTooltip(`
                `role,`
                `clField)) {`

            `return;`
        `}`

        `boolean applied =`
                `applySmtToTarget(`
                        `role,`
                        `item,`
                        `clField`
                `);`

        `if (applied`
                `&& !isValidatedSmt(item)`
                `&& Boolean.FALSE.equals(`
                `role.getContainsSmt())) {`

            `role.setContainsSmt(`
                    `Boolean.TRUE`
            `);`
        `}`
    `}`

    `private boolean hasSmtTooltip(`
            `Object target,`
            `ClField clField)`
            `throws ReflectiveOperationException {`

        `Field field =`
                `clField.getF();`

        `Field tooltipField =`
                `clField.getCl()`
                        `.getDeclaredField(`
                                `field.getName()`
                                        `+ StringHelper.TOOLTIP`
                        `);`

        `boolean accessible =`
                `tooltipField.isAccessible();`

        `try {`
            `tooltipField.setAccessible(true);`

            `return tooltipField.get(target)`
                    `!= null;`

        `} finally {`
            `tooltipField.setAccessible(`
                    `accessible`
            `);`
        `}`
    `}`

    `private List<Role> filterRoles(`
            `List<Role> roles,`
            `List<String> states,`
            `List<String> types) {`

        `if (states == null) {`
            `return new ArrayList<>(`
                    `roles`
            `);`
        `}`

        `List<Role> result =`
                `new ArrayList<>();`

        `for (Role role : roles) {`
            `if (!states.contains(`
                    `role.getRoleState())) {`

                `continue;`
            `}`

            `if (types != null`
                    `&& !types.contains(`
                    `role.getRoleIdentifier())) {`

                `continue;`
            `}`

            `result.add(role);`
        `}`

        `return result;`
    `}`

    `private boolean equalsForRoles(`
            `Role role,`
            `List<Role> roles) {`

        `for (Role existing : roles) {`
            `if (Objects.equals(`
                    `existing.getRfRole(),`
                    `role.getRfRole())`
                    `&& Objects.equals(`
                    `existing.getIdTiers(),`
                    `role.getIdTiers())`
                    `&& Objects.equals(`
                    `existing.getIdRacine(),`
                    `role.getIdRacine())`
                    `&& Objects.equals(`
                    `existing.getRoleIdentifier(),`
                    `role.getRoleIdentifier())`
                    `&& Objects.equals(`
                    `existing.getRoleEndDate(),`
                    `role.getRoleEndDate())`
                    `&& Objects.equals(`
                    `existing.getRoleStartDate(),`
                    `role.getRoleStartDate())`
                    `&& Objects.equals(`
                    `existing.getRoleState(),`
                    `role.getRoleState())`
                    `&& Objects.equals(`
                    `existing.getTimestamp(),`
                    `role.getTimestamp())) {`

                `return true;`
            `}`
        `}`

        `return false;`
    `}`

    `boolean equalsNull(`
            `Object a,`
            `Object b) {`

        `return a == null`
                `&& b == null;`
    `}`

    `// ---------------------------------------------------------------------`
    `// Courrier bancaire`
    `// ---------------------------------------------------------------------`

    `@Override`
    `public PageData<MailAddressBank, CtgResumptionKey<CourrierBancaireResumption>>`
    `getCourrierBancaire(`
            `@Valid PrimaryContractInput input,`
            `CtgResumptionKey<CourrierBancaireResumption> resumptionKey)`
            `throws ArtException {`

        `try {`
            `resumptionKey.setMaxRecords(10);`

            `PageData<MailAddressBank, CtgResumptionKey<CourrierBancaireResumption>> page =`
                    `ctgFacade.getCourrierBancaire(`
                            `input,`
                            `resumptionKey`
                    `);`

            `mapSmtToMailAddresses(`
                    `page.getData(),`
                    `input.getIdCp()`
            `);`

            `return page;`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.error(`
                    `e.toString(),`
                    `e`
            `);`

            `throw new ArtException(`
                    `e.getErrorCode(),`
                    `e.getMessageCode()`
            `);`
        `}`
    `}`

    `private void mapSmtToMailAddresses(`
            `List<MailAddressBank> mailAddresses,`
            `Integer idCp) {`

        `if (CollectionUtils.isEmpty(mailAddresses)) {`
            `return;`
        `}`

        `for (MailAddressBank mailAddress : mailAddresses) {`
            `mapSmtToMailAddress(`
                    `mailAddress,`
                    `idCp`
            `);`
        `}`
    `}`

    `private void mapSmtToMailAddress(`
            `MailAddressBank mailAddress,`
            `Integer idCp) {`

        `List<SMTOutput> smtList =`
                `getSmtForPrimaryContract(`
                        `mailAddress`
                                `.getIdPrimaryContract()`
                `);`

        `if (CollectionUtils.isEmpty(smtList)) {`
            `return;`
        `}`

        `for (SMTOutput item : smtList) {`
            `try {`
                `mapSmtItemToMailAddress(`
                        `mailAddress,`
                        `item`
                `);`

            `} catch (ReflectiveOperationException | IllegalArgumentException e) {`
                `LOGGER.error(`
                        `ERROR_MAILBANK_SMT`
                                `+ idCp,`
                        `e`
                `);`
            `}`
        `}`
    `}`

    `private void mapSmtItemToMailAddress(`
            `MailAddressBank mailAddress,`
            `SMTOutput item)`
            `throws ReflectiveOperationException {`

        `String refAtb =`
                `item.getReferenceAttributSMT();`

        `if (refAtb == null) {`
            `return;`
        `}`

        `if (!Objects.equals(`
                `item.getReferenceTechniqueSMT(),`
                `mailAddress.getKey())) {`

            `return;`
        `}`

        `if (LOGGER.isDebugEnabled()) {`
            `LOGGER.debug(`
                    `REF_ATB,`
                    `refAtb`
            `);`
        `}`

        `ClField clField =`
                `resolveMailAddressSmtField(`
                        `item`
                `);`

        `Object target =`
                `refAtb.endsWith(".COU")`
                        `? mailAddress.getPttAdress()`
                        `: mailAddress;`

        `boolean applied =`
                `applySmtToTarget(`
                        `target,`
                        `item,`
                        `clField`
                `);`

        `if (applied`
                `&& !isValidatedSmt(item)) {`

            `mailAddress.setContainsSmt(`
                    `Boolean.TRUE`
            `);`
        `}`
    `}`

    `// ---------------------------------------------------------------------`
    `// Historique résidence`
    `// ---------------------------------------------------------------------`

    `@Override`
    `public PageData<TieHistoRes, CtgResumptionKey<TieHistoResResumption>>`
    `getTieHistoResForThirdParty(`
            `@Valid TieInput in,`
            `CtgResumptionKey<TieHistoResResumption> resumptionKey)`
            `throws ArtException {`

        `try {`
            `resumptionKey.setMaxRecords(100);`

            `return ctgFacade`
                    `.getTieHistoResForThirdParty(`
                            `in,`
                            `resumptionKey`
                    `);`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.error(`
                    `ERROR_HISTO_RES,`
                    `e`
            `);`

            `throw new ArtException(`
                    `e.getErrorCode(),`
                    `e.getMessageCode()`
            `);`
        `}`
    `}`

    `// ---------------------------------------------------------------------`
    `// Historique RTS`
    `// ---------------------------------------------------------------------`

    `@Override`
    `public PageData<TieTaxRts, CtgResumptionKey<TieTaxRtsResumption>>`
    `getHistoTieTaxRtsForThirdParty(`
            `@Valid TieInput in,`
            `@Valid CtgResumptionKey<TieTaxRtsResumption> resumptionKey)`
            `throws ArtException {`

        `try {`
            `resumptionKey.setMaxRecords(100);`

            `PageData<TieTaxRts, CtgResumptionKey<TieTaxRtsResumption>> page =`
                    `ctgFacade`
                            `.getHistoTieTaxRtsForThirdParty(`
                                    `in,`
                                    `resumptionKey`
                            `);`

            `List<SMTOutput> smtList =`
                    `getSmtForTie(`
                            `in.getIdTiers()`
                    `);`

            `for (TieTaxRts taxRts : page.getData()) {`
                `initializeTaxRtsScreen(`
                        `taxRts`
                `);`

                `mapSmtToTaxRts(`
                        `taxRts,`
                        `smtList`
                `);`
            `}`

            `return page;`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.error(`
                    `ERROR_HISTO_RES_FOR,`
                    `e`
            `);`

            `throw new ArtException(`
                    `e.getErrorCode(),`
                    `e.getMessageCode()`
            `);`
        `}`
    `}`

    `private void initializeTaxRtsScreen(`
            `TieTaxRts taxRts) {`

        `taxRts.setRtsResidenceForceCountryTable(`
                `taxRts.getRtsResidenceForceCountry()`
        `);`

        `taxRts.setRtsCommentTable(`
                `taxRts.getRtsComment()`
        `);`

        `taxRts.setRtsStartDateTable(`
                `taxRts.getRtsStartDate()`
        `);`

        `taxRts.setRtsEndDateTable(`
                `taxRts.getRtsEndDate()`
        `);`

        `taxRts.setRtsForceReasonTable(`
                `taxRts.getRtsForceReason()`
        `);`

        `taxRts.setRtsForceTaxNumberTable(`
                `taxRts.getRtsForceTaxNumber()`
        `);`

        `taxRts.setState(State.read);`
    `}`

    `private void mapSmtToTaxRts(`
            `TieTaxRts taxRts,`
            `List<SMTOutput> smtList) {`

        `if (CollectionUtils.isEmpty(smtList)) {`
            `return;`
        `}`

        `for (SMTOutput item : smtList) {`
            `if (!matchesReference(`
                    `item,`
                    `taxRts.getReferenceRts())) {`

                `continue;`
            `}`

            `try {`
                `ClField clField =`
                        `resolveStandardSmtField(`
                                `item,`
                                `false`
                        `);`

                `boolean applied =`
                        `applySmtToTarget(`
                                `taxRts,`
                                `item,`
                                `clField`
                        `);`

                `if (applied`
                        `&& !isValidatedSmt(item)) {`

                    `taxRts.setContainsSmt(`
                            `Boolean.TRUE`
                    `);`
                `}`

            `} catch (ReflectiveOperationException | IllegalArgumentException e) {`
                `LOGGER.error(`
                        `ERROR_MAP_SMT`
                                `+ taxRts.getReferenceRts(),`
                        `e`
                `);`
            `}`
        `}`
    `}`

    `// ---------------------------------------------------------------------`
    `// Historique résidence fiscale`
    `// ---------------------------------------------------------------------`

    `@Override`
    `public PageData<TieTaxResidence, CtgResumptionKey<TieTaxResidenceResumption>>`
    `getHistoTieTaxResidenceForThirdParty(`
            `@Valid TieInput in,`
            `@Valid CtgResumptionKey<TieTaxResidenceResumption> resumptionKey)`
            `throws ArtException {`

        `try {`
            `resumptionKey.setMaxRecords(100);`

            `PageData<TieTaxResidence, CtgResumptionKey<TieTaxResidenceResumption>> page =`
                    `ctgFacade`
                            `.getHistoTieTaxResidenceForThirdParty(`
                                    `in,`
                                    `resumptionKey`
                            `);`

            `List<SMTOutput> smtList =`
                    `getSmtForTie(`
                            `in.getIdTiers()`
                    `);`

            `for (TieTaxResidence residence : page.getData()) {`
                `residence.manageInitScreen();`

                `mapSmtToTaxResidence(`
                        `residence,`
                        `smtList`
                `);`
            `}`

            `return page;`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.error(`
                    `ERROR_HISTO_TAX_RES,`
                    `e`
            `);`

            `throw new ArtException(`
                    `e.getErrorCode(),`
                    `e.getMessageCode()`
            `);`
        `}`
    `}`

    `private void mapSmtToTaxResidence(`
            `TieTaxResidence residence,`
            `List<SMTOutput> smtList) {`

        `if (CollectionUtils.isEmpty(smtList)) {`
            `return;`
        `}`

        `for (SMTOutput item : smtList) {`
            `if (!matchesReference(`
                    `item,`
                    `residence.getReferenceResidence())) {`

                `continue;`
            `}`

            `try {`
                `ClField clField =`
                        `resolveStandardSmtField(`
                                `item,`
                                `false`
                        `);`

                `boolean applied =`
                        `applySmtToTarget(`
                                `residence,`
                                `item,`
                                `clField`
                        `);`

                `if (!applied) {`
                    `continue;`
                `}`

                `/*`
                 `* Conserve le comportement historique :`
                 `* la valeur est recalculée pour chaque SMT applicable.`
                 `*/`
                `residence.setContainsEssentialData(`
                        `isSerSmt(item)`
                `);`

                `if (!isValidatedSmt(item)) {`
                    `residence.setContainsSmt(`
                            `Boolean.TRUE`
                    `);`
                `}`

            `} catch (ReflectiveOperationException | IllegalArgumentException e) {`
                `LOGGER.error(`
                        `ERROR_MAP_SMT`
                                `+ residence.getReferenceResidence(),`
                        `e`
                `);`
            `}`
        `}`
    `}`

    `public List<TieTaxResidence> getAllTaxResidences(`
            `@Valid final TieInput in)`
            `throws ArtException {`

        `List<TieTaxResidence> result =`
                `new ArrayList<>();`

        `TieTaxResidenceResumption initial =`
                `new TieTaxResidenceResumption();`

        `initial.setRefDomFis("");`

        `CtgResumptionKey<TieTaxResidenceResumption> resumptionKey =`
                `new CtgResumptionKey<>();`

        `resumptionKey.setMaxRecords(100);`
        `resumptionKey.setResumptionKey(initial);`

        `PageData<TieTaxResidence, CtgResumptionKey<TieTaxResidenceResumption>> page;`

        `do {`
            `page =`
                    `getHistoTieTaxResidenceForThirdParty(`
                            `in,`
                            `resumptionKey`
                    `);`

            `List<TieTaxResidence> residences =`
                    `page.getData();`

            `if (residences != null) {`
                `result.addAll(`
                        `residences`
                `);`
            `}`

            `resumptionKey =`
                    `page.getResumptionKey();`

        `} while (page.hasNext());`

        `return result;`
    `}`

    `// ---------------------------------------------------------------------`
    `// US Person`
    `// ---------------------------------------------------------------------`

    `public List<TieUSPerson> getAllTieUSPersonForThirdParty(`
            `@Valid final TieInput in)`
            `throws ArtException {`

        `List<TieUSPerson> result =`
                `new ArrayList<>();`

        `TieUSPersonResumption initial =`
                `new TieUSPersonResumption();`

        `initial.setRefUSPerson("");`

        `CtgResumptionKey<TieUSPersonResumption> resumptionKey =`
                `new CtgResumptionKey<>();`

        `resumptionKey.setMaxRecords(100);`
        `resumptionKey.setResumptionKey(initial);`

        `PageData<TieUSPerson, CtgResumptionKey<TieUSPersonResumption>> page;`

        `do {`
            `page =`
                    `getHistoTieUSPersonForThirdParty(`
                            `in,`
                            `resumptionKey`
                    `);`

            `List<TieUSPerson> usPersons =`
                    `page.getData();`

            `if (usPersons != null) {`
                `result.addAll(`
                        `usPersons`
                `);`
            `}`

            `resumptionKey =`
                    `page.getResumptionKey();`

        `} while (page.hasNext());`

        `return result;`
    `}`

    `@Override`
    `public PageData<TieUSPerson, CtgResumptionKey<TieUSPersonResumption>>`
    `getHistoTieUSPersonForThirdParty(`
            `@Valid TieInput in,`
            `@Valid CtgResumptionKey<TieUSPersonResumption> resumptionKey)`
            `throws ArtException {`

        `try {`
            `resumptionKey.setMaxRecords(100);`

            `PageData<TieUSPerson, CtgResumptionKey<TieUSPersonResumption>> page =`
                    `ctgFacade`
                            `.getHistoTieUSPersonForThirdParty(`
                                    `in,`
                                    `resumptionKey`
                            `);`

            `List<SMTOutput> smtList =`
                    `getSmtForTie(`
                            `in.getIdTiers()`
                    `);`

            `for (TieUSPerson usPerson : page.getData()) {`
                `initializeUsPersonScreen(`
                        `usPerson`
                `);`

                `mapSmtToUsPerson(`
                        `usPerson,`
                        `smtList`
                `);`
            `}`

            `return page;`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.error(`
                    `ERROR_HISTO_TIE_US_PER,`
                    `e`
            `);`

            `throw new ArtException(`
                    `e.getErrorCode(),`
                    `e.getMessageCode()`
            `);`
        `}`
    `}`

    `private void initializeUsPersonScreen(`
            `TieUSPerson usPerson) {`

        `usPerson.setTieIsUSPersonScreen(`
                `usPerson.getTieIsUSPerson()`
        `);`

        `usPerson.setTieUSPersonStartDateScreen(`
                `usPerson.getTieUSPersonStartDate()`
        `);`

        `usPerson.setTieUSPersonEndDateScreen(`
                `usPerson.getTieUSPersonEndDate()`
        `);`

        `usPerson.setState(State.read);`
    `}`

    `private void mapSmtToUsPerson(`
            `TieUSPerson usPerson,`
            `List<SMTOutput> smtList) {`

        `if (CollectionUtils.isEmpty(smtList)) {`
            `return;`
        `}`

        `for (SMTOutput item : smtList) {`
            `if (!matchesReference(`
                    `item,`
                    `usPerson.getReferenceUSPerson())) {`

                `continue;`
            `}`

            `try {`
                `ClField clField =`
                        `resolveStandardSmtField(`
                                `item,`
                                `false`
                        `);`

                `boolean applied =`
                        `applySmtToTarget(`
                                `usPerson,`
                                `item,`
                                `clField`
                        `);`

                `if (!applied) {`
                    `continue;`
                `}`

                `usPerson.setContainsEssentialData(`
                        `isSerSmt(item)`
                `);`

                `if (!isValidatedSmt(item)) {`
                    `usPerson.setContainsSmt(`
                            `Boolean.TRUE`
                    `);`
                `}`

            `} catch (ReflectiveOperationException | IllegalArgumentException e) {`
                `LOGGER.error(`
                        `ERROR_MAP_SMT`
                                `+ usPerson.getReferenceUSPerson(),`
                        `e`
                `);`
            `}`
        `}`
    `}`

    `// ---------------------------------------------------------------------`
    `// Other facade services`
    `// ---------------------------------------------------------------------`

    `@Override`
    `public ResourceInfo getResourceInfo(`
            `@Valid ResourceInput in)`
            `throws ArtException {`

        `try {`
            `return ctgFacade.getResourceInfo(in);`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.error(`
                    `ERROR_ACCESS,`
                    `e`
            `);`

            `throw new ArtException(`
                    `e.getErrorCode(),`
                    `e.getMessageCode()`
            `);`
        `}`
    `}`

    `@Override`
    `public Boolean reinit4eyesCaching() {`
        `initEmployeSER();`
        `initFourEyesSMT();`

        `return employeSER.get() != null;`
    `}`

    `@Override`
    `public FormatedMailAdressBank getFormatedMailAddressBank(`
            `@Valid MailAddressBank input,`
            `@Valid PrimaryContract primaryContract)`
            `throws ArtException {`

        `try {`
            `return ctgFacade`
                    `.getFormatedMailAddressBank(`
                            `input,`
                            `primaryContract`
                    `);`

        `} catch (CtgProgramExecutionException e) {`
            `LOGGER.error(`
                    `ERROR_MAILFORMAT,`
                    `e`
            `);`

            `throw new ArtException(`
                    `e.getErrorCode(),`
                    `e.getMessageCode()`
            `);`
        `}`
    `}`

    `@Override`
    `public CheckNifOutput isNifValid(`
            `@Valid CheckNifInput in)`
            `throws ArtException {`

        `return ctgFacade.isNifValid(in);`
    `}`

    `@Override`
    `public TieOutputRTSCountry getRTSCountryForThirdparty(`
            `@Valid TieInputForCountryRtsCheck in)`
            `throws ArtException {`

        `return ctgFacade`
                `.getRTSCountryForThirdparty(in);`
    `}`

    `@Override`
    `public List<CheckTieAeoiRoleOutput> getListCheckTieAeoiRoleOutput(`
            `@Valid List<TieInput> listIdTie)`
            `throws ArtException {`

        `return ctgFacade`
                `.getListCheckTieAeoiRoleOutput(`
                        `listIdTie`
                `);`
    `}`

    `@Override`
    `public List<CheckNIFFormatOutputDTO> validateNif(`
            `@Valid List<CheckNIFFormatInputDTO> in)`
            `throws ArtException {`

        `return ctgFacade.validateNif(in);`
    `}`

    `@Override`
    `public List<ConsolidationReglementaireDTO>`
    `getAllConsolidationReglementaireForThirdParty(`
            `@Valid TieInput in)`
            `throws ArtException {`

        `List<ConsolidationReglementaireDTO> result =`
                `ctgFacade`
                        `.getAllConsolidationReglementaireForThirdParty(`
                                `in`
                        `);`

        `List<SMTOutput> smtList =`
                `getSmtForTie(`
                        `in.getIdTiers()`
                `);`

        `if (CollectionUtils.isEmpty(result)) {`
            `return result;`
        `}`

        `SmtFieldResolver resolver =`
                `new SmtFieldResolver() {`
                    `@Override`
                    `public ClField getField(`
                            `String refAtb,`
                            `Boolean isPM) {`

                        `return ServiceFacadeImpl.this`
                                `.getField(`
                                        `refAtb,`
                                        `isPM`
                                `);`
                    `}`
                `};`

        `for (ConsolidationReglementaireDTO dto : result) {`
            `smtMappingHelper`
                    `.initializeConsolidationScreenFields(`
                            `dto`
                    `);`

            `if (CollectionUtils.isNotEmpty(smtList)) {`
                `smtMappingHelper`
                        `.mapSmtToConsolidationDto(`
                                `dto,`
                                `smtList,`
                                `resolver`
                        `);`
            `}`
        `}`

        `return result;`
    `}`

    `// ---------------------------------------------------------------------`
    `// IHUB / role blocking`
    `// ---------------------------------------------------------------------`

    `private void applyIhubRules(`
            `List<Role> roles,`
            `Integer primaryContractId)`
            `throws ArtException {`

        `if (!ACTIVE_IHUB_CASCADING) {`
            `return;`
        `}`

        `if (!doesPrimaryContractQualifyForIhub(`
                `primaryContractId)) {`

            `return;`
        `}`

        `for (Role role : roles) {`
            `if (isIhubRole(role)) {`
                `role.setIsNotIhubPerimeter(`
                        `Boolean.FALSE`
                `);`
            `}`
        `}`
    `}`

    `private boolean isIhubRole(`
            `Role role) {`

        `String identifier =`
                `role.getRoleIdentifier();`

        `return Identifier.BECO`
                `.getCode()`
                `.equals(identifier)`
                `|| Identifier.ACTIONNAIRE`
                `.getCode()`
                `.equals(identifier);`
    `}`

    `private boolean doesPrimaryContractQualifyForIhub(`
            `Integer primaryContractId)`
            `throws ArtException {`

        `LOGGER.info(`
                `"call AuthorizedIHUBService: : doesPrimaryContractQualifyForIhub"`
        `);`

        `try {`
            `return authorizedIHUBService`
                    `.doesPrimaryContractQualifyForIhub(`
                            `String.valueOf(`
                                    `primaryContractId`
                            `)`
                    `);`

        `} catch (RsaFaultException e) {`
            `LOGGER.error(`
                    `"Une erreur est survenue lors de l'appel du service AuthorizedIHUBService sur la racine : {}",`
                    `primaryContractId,`
                    `e`
            `);`

            `throw new ArtException(e);`
        `}`
    `}`

    `private void manageAlertBloccageRole(`
            `List<Role> roles)`
            `throws ArtException {`

        `for (Role role : roles) {`
            `manageSafeDepositBox(`
                    `role`
            `);`

            `manageCards(`
                    `role`
            `);`
        `}`
    `}`

    `private void manageSafeDepositBox(`
            `Role role)`
            `throws ArtException {`

        `Integer idRacine =`
                `role.getIdRacine();`

        `Integer idTiers =`
                `role.getIdTiers();`

        `try {`
            `List<SafeDepositBoxContract> contracts =`
                    `servicesContractManagement`
                            `.getListSafeDepositBoxContracts(`
                                    `new SafeDepositBoxContractRequest(`
                                            `idRacine,`
                                            `idTiers`
                                    `)`
                            `);`

            `LOGGER.info(`
                    `"call SOA Service Contract Management for idRacine[{}]/idTiers[{}]. Has [{}] contracts",`
                    `idRacine,`
                    `idTiers,`
                    `contracts.size()`
            `);`

            `if (CollectionUtils.isNotEmpty(`
                    `contracts)) {`

                `role.setContainsCoffre(`
                        `Boolean.TRUE`
                `);`
            `}`

        `} catch (RsaFaultException e) {`
            `LOGGER.error(`
                    `"Une erreur est survenue lors de l'appel de servicesContractManagement sur le couple idRacine[{}]/idTiers[{}]",`
                    `idRacine,`
                    `idTiers,`
                    `e`
            `);`

            `throw new ArtException(e);`
        `}`
    `}`

    `private void manageCards(`
            `Role role)`
            `throws ArtException {`

        `Integer idRacine =`
                `role.getIdRacine();`

        `Integer idTiers =`
                `role.getIdTiers();`

        `ActiveContractInput input =`
                `new ActiveContractInput();`

        `input.setIdTier(`
                `String.valueOf(`
                        `idTiers`
                `)`
        `);`

        `input.setPrimaryContractId(`
                `String.valueOf(`
                        `idRacine`
                `)`
        `);`

        `try {`
            `boolean hasActiveContract =`
                    `cardsService`
                            `.hasActiveContract(`
                                    `input`
                            `);`

            `LOGGER.info(`
                    `"call SOA Cards for idRacine[{}]/idTiers[{}]. Has active contract ? ->[{}]",`
                    `idRacine,`
                    `idTiers,`
                    `hasActiveContract`
                            `? "Yes"`
                            `: "No"`
            `);`

            `if (hasActiveContract) {`
                `role.setContainsCarte(`
                        `Boolean.TRUE`
                `);`
            `}`

        `} catch (RsaFaultException e) {`
            `LOGGER.error(`
                    `"Une erreur est survenue lors de l'appel du soa cards sur le couple idRacine[{}]/idTiers[{}]",`
                    `idRacine,`
                    `idTiers,`
                    `e`
            `);`

            `throw new ArtException(e);`
        `}`
    `}`

    `// ---------------------------------------------------------------------`
    `// ClField`
    `// ---------------------------------------------------------------------`

    `public static class ClField {`

        `private Class<?> cl;`
        `private Field f;`

        `public ClField(`
                `Class<?> cl,`
                `Field f) {`

            `this.cl = cl;`
            `this.f = f;`
        `}`

        `public Class<?> getCl() {`
            `return cl;`
        `}`

        `public void setCl(`
                `Class<?> cl) {`

            `this.cl = cl;`
        `}`

        `public Field getF() {`
            `return f;`
        `}`

        `public void setF(`
                `Field f) {`

            `this.f = f;`
        `}`
    `}`
`}`