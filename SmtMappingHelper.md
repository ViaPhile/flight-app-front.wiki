`package lu.bgl.art.main.helper;`

`import lu.bgl.art.main.dto.SMTOutput;`
`import lu.bgl.art.main.dto.ctg.ConsolidationReglementaireDTO;`
`import lu.bgl.art.main.dto.ctg.FatcaSignaletiquePMDTO;`
`import lu.bgl.art.main.dto.ctg.FatcaStatusTiersDTO;`
`import lu.bgl.art.main.dto.ctg.StatutReglementaireDTO;`
`import lu.bgl.art.main.dto.helper.StringHelper;`
`import lu.bgl.art.main.facade.ServiceFacadeImpl;`
`import org.apache.commons.collections.CollectionUtils;`
`import org.checkerframework.checker.nullness.qual.Nullable;`
`import org.joda.time.LocalDate;`
`import org.slf4j.Logger;`
`import org.slf4j.LoggerFactory;`

`import javax.validation.Valid;`
`import javax.validation.constraints.Size;`
`import java.io.Serializable;`
`import java.lang.reflect.Field;`
`import java.util.List;`
`import java.util.Objects;`
`import java.util.Set;`
`import java.util.regex.Pattern;`

`/**`
 `* Helper pour le mapping des SMT vers les DTOs`
 `* de consolidation réglementaire.`
 `*`
 `* Compatible Java 7 avec gestion de la réflexion.`
 `*/`
`public class SmtMappingHelper {`

    `private static final Logger LOGGER =`
            `LoggerFactory.getLogger(SmtMappingHelper.class);`

    `private static final String NULL_DATASET_VALUE =`
            `"0000";`

    `private static final String MIN_DATE_VALUE =`
            `"01.01.0001";`

    `private static final Pattern DATE_SEPARATOR_PATTERN =`
            `Pattern.compile("\\.");`

    `/**`
     `* Provider permettant de récupérer à chaque utilisation`
     `* le snapshot courant des employés SER.`
     `*`
     `* Cela évite que SmtMappingHelper conserve une ancienne`
     `* instance du Set lorsque ServiceFacadeImpl remplace son`
     `* AtomicReference.`
     `*/`
    `private final EmployeSERProvider employeSERProvider;`

    `/**`
     `* Interface volontairement Java 7 compatible.`
     `*`
     `* On n'utilise pas java.util.function.Supplier,`
     `* disponible seulement à partir de Java 8.`
     `*/`
    `public interface EmployeSERProvider {`

        `Set<String> getEmployeSER();`
    `}`

    `public SmtMappingHelper(`
            `EmployeSERProvider employeSERProvider) {`

        `if (employeSERProvider == null) {`
            `throw new IllegalArgumentException(`
                    `"Le provider employeSER ne peut pas être null"`
            `);`
        `}`

        `this.employeSERProvider =`
                `employeSERProvider;`
    `}`

    `/**`
     `* Mappe les SMT vers un DTO de consolidation réglementaire.`
     `*/`
    `public void mapSmtToConsolidationDto(`
            `@Valid ConsolidationReglementaireDTO dto,`
            `@Valid List<SMTOutput> smtList,`
            `SmtFieldResolver fieldResolver) {`

        `validateConsolidationArguments(`
                `dto,`
                `fieldResolver`
        `);`

        `if (CollectionUtils.isEmpty(smtList)) {`
            `return;`
        `}`

        `for (SMTOutput smt : smtList) {`

            `if (!isSmtValid(smt)) {`
                `continue;`
            `}`

            `if (LOGGER.isDebugEnabled()) {`
                `LOGGER.debug(`
                        `"Ref Atb = {}",`
                        `smt.getReferenceAttributSMT()`
                `);`
            `}`

            `mapSmtSafely(`
                    `dto,`
                    `smt,`
                    `fieldResolver`
            `);`
        `}`
    `}`

    `private void validateConsolidationArguments(`
            `ConsolidationReglementaireDTO dto,`
            `SmtFieldResolver fieldResolver) {`

        `if (dto == null) {`
            `throw new IllegalArgumentException(`
                    `"Le DTO de consolidation ne peut pas être null"`
            `);`
        `}`

        `if (fieldResolver == null) {`
            `throw new IllegalArgumentException(`
                    `"Le fieldResolver ne peut pas être null"`
            `);`
        `}`
    `}`

    `/**`
     `* Isole volontairement les exceptions de réflexion pour une SMT.`
     `* Une SMT invalide ne doit pas empêcher le traitement des suivantes.`
     `*/`
    `private void mapSmtSafely(`
            `ConsolidationReglementaireDTO dto,`
            `SMTOutput smt,`
            `SmtFieldResolver fieldResolver) {`

        `try {`
            `mapSmtToMatchingDto(`
                    `dto,`
                    `smt,`
                    `fieldResolver`
            `);`

        `} catch (IllegalAccessException e) {`
            `LOGGER.error(`
                    `"Erreur d'accès lors du mapping des SMT. ID = {}",`
                    `dto.getReference(),`
                    `e`
            `);`

        `} catch (NoSuchFieldException e) {`
            `LOGGER.error(`
                    `"Champ introuvable lors du mapping des SMT. ID = {}",`
                    `dto.getReference(),`
                    `e`
            `);`
        `}`
    `}`

    `/**`
     `* Initialise tous les champs écran d'un DTO`
     `* de consolidation réglementaire.`
     `*/`
    `public void initializeConsolidationScreenFields(`
            `@Valid ConsolidationReglementaireDTO dto) {`

        `if (dto == null) {`
            `throw new IllegalArgumentException(`
                    `"Le DTO de consolidation ne peut pas être null"`
            `);`
        `}`

        `initializeMainFields(dto);`

        `if (dto.getAeoiStatus() != null) {`
            `initializeAeoiStatusFields(`
                    `dto.getAeoiStatus()`
            `);`
        `}`

        `if (dto.getFatcaSignaletiquePM() != null) {`
            `initializeFatcaSignaletiquePMFields(`
                    `dto.getFatcaSignaletiquePM()`
            `);`
        `}`

        `if (dto.getFatcaUsStatus() != null) {`
            `initializeFatcaUsStatusFields(`
                    `dto.getFatcaUsStatus()`
            `);`
        `}`
    `}`

    `/**`
     `* Cast une valeur String vers le type attendu`
     `* par le champ DTO.`
     `*/`
    `public Object castSmtValue(`
            `String value,`
            `Field field) {`

        `if (value == null || field == null) {`
            `return null;`
        `}`

        `Class<?> fieldType =`
                `field.getType();`

        `int maxLength =`
                `getMaxLength(field);`

        `try {`
            `if (String.class.equals(fieldType)) {`
                `return castToString(`
                        `value,`
                        `maxLength`
                `);`
            `}`

            `if (LocalDate.class.equals(fieldType)) {`
                `return castToLocalDate(value);`
            `}`

            `Serializable serializableValue =`
                    `getSerializable(`
                            `value,`
                            `fieldType`
                    `);`

            `if (serializableValue != null) {`
                `return serializableValue;`
            `}`

        `} catch (NumberFormatException e) {`
            `LOGGER.warn(`
                    `"Erreur de format numérique lors du cast de la valeur SMT: {}",`
                    `value,`
                    `e`
            `);`

            `return null;`
        `}`

        `LOGGER.warn(`
                `"Type de champ non supporté pour le cast SMT: {}",`
                `fieldType.getName()`
        `);`

        `return null;`
    `}`

    `private static @Nullable Serializable getSerializable(`
            `String value,`
            `Class<?> fieldType) {`

        `if (Boolean.class.equals(fieldType)) {`
            `return Boolean.valueOf(value);`
        `}`

        `if (Integer.class.equals(fieldType)) {`
            `return Integer.valueOf(value);`
        `}`

        `if (Long.class.equals(fieldType)) {`
            `return Long.valueOf(value);`
        `}`

        `if (Double.class.equals(fieldType)) {`
            `return Double.valueOf(value);`
        `}`

        `return null;`
    `}`

    `/**`
     `* Mappe une SMT vers un DTO générique.`
     `*/`
    `public void mapSmtToDto(`
            `Object targetDto,`
            `@Valid SMTOutput smt,`
            `String refAtb,`
            `SmtFieldResolver fieldResolver,`
            `Boolean isPM)`
            `throws IllegalAccessException,`
            `NoSuchFieldException {`

        `validateMapSmtToDtoArguments(`
                `targetDto,`
                `smt,`
                `refAtb,`
                `fieldResolver`
        `);`

        `ServiceFacadeImpl.ClField clField =`
                `fieldResolver.getField(`
                        `refAtb,`
                        `isPM`
                `);`

        `if (!isDtoMatchingField(`
                `targetDto,`
                `clField)) {`

            `LOGGER.debug(`
                    `"Pas de correspondance entre le DTO cible et le champ pour refAtb: {}",`
                    `refAtb`
            `);`

            `return;`
        `}`

        `Field field =`
                `clField.getF();`

        `DtoFieldSet fieldSet =`
                `createFieldSet(`
                        `field,`
                        `clField.getCl()`
                `);`

        `transferFieldValueSafe(`
                `field,`
                `targetDto,`
                `fieldSet.getModifiedField()`
        `);`

        `setSmtOldValueSafe(`
                `field,`
                `targetDto,`
                `smt`
        `);`

        `setValidationStatusSafe(`
                `targetDto,`
                `smt,`
                `fieldSet.getValidationField()`
        `);`

        `setTooltipSafe(`
                `targetDto,`
                `smt,`
                `fieldSet.getTooltipField()`
        `);`

        `updateSmtFlags(`
                `targetDto,`
                `clField.getCl(),`
                `smt`
        `);`
    `}`

    `private static void validateMapSmtToDtoArguments(`
            `Object targetDto,`
            `SMTOutput smt,`
            `String refAtb,`
            `SmtFieldResolver fieldResolver) {`

        `if (targetDto == null) {`
            `throw new IllegalArgumentException(`
                    `"Le DTO cible ne peut pas être null"`
            `);`
        `}`

        `if (smt == null) {`
            `throw new IllegalArgumentException(`
                    `"La SMT ne peut pas être null"`
            `);`
        `}`

        `if (refAtb == null`
                `|| refAtb.isEmpty()) {`

            `throw new IllegalArgumentException(`
                    `"La référence d'attribut ne peut pas être null ou vide"`
            `);`
        `}`

        `if (fieldResolver == null) {`
            `throw new IllegalArgumentException(`
                    `"Le fieldResolver ne peut pas être null"`
            `);`
        `}`
    `}`

    `// ---------------------------------------------------------------------`
    `// Initialisation des champs écran`
    `// ---------------------------------------------------------------------`

    `private static void initializeMainFields(`
            `ConsolidationReglementaireDTO dto) {`

        `dto.setEndDateScreen(`
                `dto.getEndDate()`
        `);`

        `dto.setStartDateScreen(`
                `dto.getStartDate()`
        `);`
    `}`

    `private static void initializeAeoiStatusFields(`
            `StatutReglementaireDTO aeoiStatus) {`

        `aeoiStatus.setStatusAEOIEntitySubTypeScreen(`
                `aeoiStatus.getStatusAEOIEntitySubType()`
        `);`

        `aeoiStatus.setStatusAEOIEntityTypeScreen(`
                `aeoiStatus.getStatusAEOIEntityType()`
        `);`
    `}`

    `private static void initializeFatcaSignaletiquePMFields(`
            `FatcaSignaletiquePMDTO fatcaPm) {`

        `fatcaPm.setCommentScreen(`
                `fatcaPm.getComment()`
        `);`

        `fatcaPm.setControllingPersonsScreen(`
                `fatcaPm.getControllingPersons()`
        `);`

        `fatcaPm.setEntityInvestScreen(`
                `fatcaPm.getEntityInvest()`
        `);`

        `fatcaPm.setGiinScreen(`
                `fatcaPm.getGiin()`
        `);`

        `fatcaPm.setGiinSpScreen(`
                `fatcaPm.getGiinSp()`
        `);`

        `fatcaPm.setIsUSResidentScreen(`
                `fatcaPm.getIsUSResident()`
        `);`

        `fatcaPm.setSpecificCodeUSAScreen(`
                `fatcaPm.getSpecificCodeUSA()`
        `);`

        `fatcaPm.setWaitingGiinScreen(`
                `fatcaPm.getWaitingGiin()`
        `);`
    `}`

    `private static void initializeFatcaUsStatusFields(`
            `FatcaStatusTiersDTO fatcaUsStatus) {`

        `fatcaUsStatus.setFatcaStatusTiersScreen(`
                `fatcaUsStatus.getFatcaStatusTiers()`
        `);`

        `fatcaUsStatus.setStatusFatcaUSEntityTypeScreen(`
                `fatcaUsStatus.getStatusFatcaUSEntityType()`
        `);`
    `}`

    `// ---------------------------------------------------------------------`
    `// Mapping consolidation`
    `// ---------------------------------------------------------------------`

    `private void mapSmtToMatchingDto(`
            `ConsolidationReglementaireDTO dto,`
            `SMTOutput smt,`
            `SmtFieldResolver fieldResolver)`
            `throws IllegalAccessException,`
            `NoSuchFieldException {`

        `String refTech =`
                `smt.getReferenceTechniqueSMT();`

        `String refAtb =`
                `smt.getReferenceAttributSMT();`

        `if (Objects.equals(`
                `refTech,`
                `dto.getReference())) {`

            `mapSmtToDto(`
                    `dto,`
                    `smt,`
                    `refAtb,`
                    `fieldResolver,`
                    `Boolean.TRUE`
            `);`

            `return;`
        `}`

        `if (dto.getAeoiStatus() != null`
                `&& Objects.equals(`
                `refTech,`
                `dto.getAeoiStatus()`
                        `.getReference())) {`

            `mapSmtToDto(`
                    `dto.getAeoiStatus(),`
                    `smt,`
                    `refAtb,`
                    `fieldResolver,`
                    `Boolean.TRUE`
            `);`

            `return;`
        `}`

        `if (dto.getFatcaSignaletiquePM() != null`
                `&& Objects.equals(`
                `refTech,`
                `dto.getFatcaSignaletiquePM()`
                        `.getReference())) {`

            `mapSmtToDto(`
                    `dto.getFatcaSignaletiquePM(),`
                    `smt,`
                    `refAtb,`
                    `fieldResolver,`
                    `Boolean.TRUE`
            `);`

            `return;`
        `}`

        `if (dto.getFatcaUsStatus() != null`
                `&& Objects.equals(`
                `refTech,`
                `dto.getFatcaUsStatus()`
                        `.getReference())) {`

            `mapSmtToDto(`
                    `dto.getFatcaUsStatus(),`
                    `smt,`
                    `refAtb,`
                    `fieldResolver,`
                    `Boolean.TRUE`
            `);`

            `return;`
        `}`

        `LOGGER.info(`
                `"mapSmtToMatchingDto: aucune correspondance de sous-DTO trouvée pour: {}",`
                `refTech`
        `);`
    `}`

    `// ---------------------------------------------------------------------`
    `// Reflection`
    `// ---------------------------------------------------------------------`

    `/**`
     `* Transfère la valeur actuelle du champ`
     `* vers le champ "modified".`
     `*/`
    `private static void transferFieldValueSafe(`
            `Field field,`
            `Object dto,`
            `Field modifiedField)`
            `throws IllegalAccessException {`

        `Object currentValue =`
                `ReflectionHelper.getFieldValue(`
                        `field,`
                        `dto`
                `);`

        `if (currentValue != null) {`
            `ReflectionHelper.setFieldValue(`
                    `modifiedField,`
                    `dto,`
                    `currentValue`
            `);`
        `}`
    `}`

    `/**`
     `* Positionne l'ancienne valeur SMT`
     `* dans le champ réel.`
     `*/`
    `private void setSmtOldValueSafe(`
            `Field field,`
            `Object dto,`
            `SMTOutput smt)`
            `throws IllegalAccessException {`

        `Object castValue =`
                `castSmtValue(`
                        `smt.getLibelleAncienneValeurSMT(),`
                        `field`
                `);`

        `ReflectionHelper.setFieldValue(`
                `field,`
                `dto,`
                `castValue`
        `);`
    `}`

    `/**`
     `* Positionne le statut de validation.`
     `*/`
    `private static void setValidationStatusSafe(`
            `Object dto,`
            `SMTOutput smt,`
            `Field validationField)`
            `throws IllegalAccessException {`

        `boolean validated =`
                `SMTOutput.SmtState.VALI`
                        `.getCode()`
                        `.equals(`
                                `smt.getCodeEtatSMT()`
                        `);`

        `ReflectionHelper.setFieldValue(`
                `validationField,`
                `dto,`
                `validated`
        `);`
    `}`

    `/**`
     `* Positionne le tooltip contenant la SMT.`
     `*/`
    `private static void setTooltipSafe(`
            `Object dto,`
            `SMTOutput smt,`
            `Field tooltipField)`
            `throws IllegalAccessException {`

        `ReflectionHelper.setFieldValue(`
                `tooltipField,`
                `dto,`
                `smt`
        `);`
    `}`

    `// ---------------------------------------------------------------------`
    `// Conversion`
    `// ---------------------------------------------------------------------`

    `private static LocalDate castToLocalDate(`
            `String value) {`

        `if (value == null`
                `|| value.isEmpty()`
                `|| MIN_DATE_VALUE.equals(value)`
                `|| value.length() == 1) {`

            `return null;`
        `}`

        `try {`
            `if (value.contains(".")) {`
                `String[] dateParts =`
                        `DATE_SEPARATOR_PATTERN.split(`
                                `value`
                        `);`

                `if (dateParts.length == 3) {`
                    `int year =`
                            `Integer.parseInt(`
                                    `dateParts[2]`
                            `);`

                    `int month =`
                            `Integer.parseInt(`
                                    `dateParts[1]`
                            `);`

                    `int day =`
                            `Integer.parseInt(`
                                    `dateParts[0]`
                            `);`

                    `return new LocalDate(`
                            `year,`
                            `month,`
                            `day`
                    `);`
                `}`
            `}`

            `return new LocalDate(value);`

        `} catch (IllegalArgumentException e) {`
            `LOGGER.warn(`
                    `"Impossible de parser la date: {}",`
                    `value,`
                    `e`
            `);`

            `return null;`
        `}`
    `}`

    `private static String castToString(`
            `String value,`
            `int maxLength) {`

        `if (value == null) {`
            `return null;`
        `}`

        `if (NULL_DATASET_VALUE.equals(value)) {`
            `return null;`
        `}`

        `if (maxLength > 0`
                `&& value.length() > maxLength) {`

            `LOGGER.debug(`
                    `"Valeur tronquée de {} à {} caractères",`
                    `value.length(),`
                    `maxLength`
            `);`

            `return value.substring(`
                    `0,`
                    `maxLength`
            `);`
        `}`

        `return value;`
    `}`

    `private static int getMaxLength(`
            `Field field) {`

        `if (field == null) {`
            `return 0;`
        `}`

        `Size sizeAnnotation =`
                `field.getAnnotation(`
                        `Size.class`
                `);`

        `return sizeAnnotation != null`
                `? sizeAnnotation.max()`
                `: 0;`
    `}`

    `// ---------------------------------------------------------------------`
    `// Fields associés à une SMT`
    `// ---------------------------------------------------------------------`

    `private static DtoFieldSet createFieldSet(`
            `Field originalField,`
            `Class<?> dtoClass)`
            `throws NoSuchFieldException {`

        `if (originalField == null) {`
            `throw new IllegalArgumentException(`
                    `"Le champ original ne peut pas être null"`
            `);`
        `}`

        `if (dtoClass == null) {`
            `throw new IllegalArgumentException(`
                    `"La classe DTO ne peut pas être null"`
            `);`
        `}`

        `String fieldName =`
                `originalField.getName();`

        `Field modifiedField =`
                `dtoClass.getDeclaredField(`
                        `fieldName`
                                `+ StringHelper.MODIFIED`
                `);`

        `Field validationField =`
                `dtoClass.getDeclaredField(`
                        `fieldName`
                                `+ StringHelper.VALIDATION`
                `);`

        `Field tooltipField =`
                `dtoClass.getDeclaredField(`
                        `fieldName`
                                `+ StringHelper.TOOLTIP`
                `);`

        `return new DtoFieldSet(`
                `modifiedField,`
                `validationField,`
                `tooltipField`
        `);`
    `}`

    `// ---------------------------------------------------------------------`
    `// Flags SMT`
    `// ---------------------------------------------------------------------`

    `private void updateSmtFlags(`
            `Object dto,`
            `Class<?> dtoClass,`
            `SMTOutput smt)`
            `throws IllegalAccessException {`

        `if (!isValidatedSmt(smt)) {`
            `updateContainsSmtFlag(`
                    `dto,`
                    `dtoClass`
            `);`
        `}`

        `if (isEmployeSER(smt)) {`
            `updateContainsEssentialDataFlag(`
                    `dto,`
                    `dtoClass`
            `);`
        `}`
    `}`

    `private static boolean isValidatedSmt(`
            `SMTOutput smt) {`

        `return SMTOutput.SmtState.VALI`
                `.getCode()`
                `.equals(`
                        `smt.getCodeEtatSMT()`
                `);`
    `}`

    `private static void updateContainsSmtFlag(`
            `Object dto,`
            `Class<?> dtoClass)`
            `throws IllegalAccessException {`

        `try {`
            `Field containsSmtField =`
                    `dtoClass.getDeclaredField(`
                            `"containsSmt"`
                    `);`

            `Boolean currentValue =`
                    `(Boolean)`
                            `ReflectionHelper.getFieldValue(`
                                    `containsSmtField,`
                                    `dto`
                            `);`

            `if (!Boolean.TRUE.equals(`
                    `currentValue)) {`

                `ReflectionHelper.setFieldValue(`
                        `containsSmtField,`
                        `dto,`
                        `Boolean.TRUE`
                `);`
            `}`

        `} catch (NoSuchFieldException e) {`
            `/*`
             `* Tous les DTO n'ont pas nécessairement`
             `* un champ containsSmt.`
             `*/`
            `LOGGER.debug(`
                    `"Le DTO {} ne contient pas de champ containsSmt",`
                    `dtoClass.getName()`
            `);`
        `}`
    `}`

    `private static void updateContainsEssentialDataFlag(`
            `Object dto,`
            `Class<?> dtoClass)`
            `throws IllegalAccessException {`

        `try {`
            `Field essentialDataField =`
                    `dtoClass.getDeclaredField(`
                            `"containsEssentialData"`
                    `);`

            `ReflectionHelper.setFieldValue(`
                    `essentialDataField,`
                    `dto,`
                    `Boolean.TRUE`
            `);`

        `} catch (NoSuchFieldException e) {`
            `/*`
             `* L'absence du champ n'est pas nécessairement`
             `* une anomalie fonctionnelle.`
             `*/`
            `LOGGER.debug(`
                    `"Le DTO {} ne contient pas de champ containsEssentialData",`
                    `dtoClass.getName()`
            `);`
        `}`
    `}`

    `// ---------------------------------------------------------------------`
    `// Validation`
    `// ---------------------------------------------------------------------`

    `private static boolean isSmtValid(`
            `SMTOutput smt) {`

        `if (smt == null) {`
            `return false;`
        `}`

        `String refAtb =`
                `smt.getReferenceAttributSMT();`

        `String refTech =`
                `smt.getReferenceTechniqueSMT();`

        `return refAtb != null`
                `&& !refAtb.isEmpty()`
                `&& refTech != null`
                `&& !refTech.isEmpty();`
    `}`

    `private static boolean isDtoMatchingField(`
            `Object targetDto,`
            `ServiceFacadeImpl.ClField clField) {`

        `return clField != null`
                `&& clField.getCl() != null`
                `&& clField.getCl()`
                `.equals(`
                        `targetDto.getClass()`
                `);`
    `}`

    `private boolean isEmployeSER(`
            `SMTOutput smt) {`

        `Set<String> employes =`
                `employeSERProvider.getEmployeSER();`

        `return employes != null`
                `&& employes.contains(`
                        `smt.getUtilisateurSer()`
                `);`
    `}`

    `// ---------------------------------------------------------------------`
    `// DtoFieldSet`
    `// ---------------------------------------------------------------------`

    `/**`
     `* Ensemble des trois champs techniques associés`
     `* à un champ SMT :`
     `*`
     `* xxxModified`
     `* xxxValidation`
     `* xxxTooltip`
     `*/`
    `private static final class DtoFieldSet {`

        `private final Field modifiedField;`
        `private final Field validationField;`
        `private final Field tooltipField;`

        `private DtoFieldSet(`
                `Field modifiedField,`
                `Field validationField,`
                `Field tooltipField) {`

            `this.modifiedField =`
                    `modifiedField;`

            `this.validationField =`
                    `validationField;`

            `this.tooltipField =`
                    `tooltipField;`
        `}`

        `private Field getModifiedField() {`
            `return modifiedField;`
        `}`

        `private Field getValidationField() {`
            `return validationField;`
        `}`

        `private Field getTooltipField() {`
            `return tooltipField;`
        `}`
    `}`
`}`