#Medical check up program

print("Medical.ai")

import random

malaria = ["fever", "headache", "chills", "vomiting", "body weakness"]

typhoid = ["persistent fever", "abdominal pain", "headache", "diarrhea", "loss of appetite"]

cholera = ["diarrhea", "vomiting", "dehydration", "stomach pain", "muscle cramps"]

tuberculosis = ["persistent cough", "night sweats", "weight loss", "chest pain", "fever"]

pneumonia = ["cough", "chest pain", "fever", "difficulty breathing", "chills"]

diabetes = ["frequent urination", "excessive thirst", "weight loss", "fatigue", "blurred vision"]

hypertension = ["headache", "dizziness", "blurred vision", "chest pain", "shortness of breath"]

asthma = ["wheezing", "chest tightness", "cough", "difficulty breathing", "shortness of breath"]

influenza = ["fever", "cough", "sore throat", "body aches", "runny nose"]

covid_19 = ["fever", "dry cough", "fatigue", "loss of taste", "difficulty breathing"]

hepatitis_b = ["yellow eyes", "abdominal pain", "dark urine", "fatigue", "nausea"]

hepatitis_c = ["fatigue", "joint pain", "yellow skin", "abdominal pain", "nausea"]

measles = ["skin rash", "fever", "cough", "red eyes", "runny nose"]

chickenpox = ["itchy rash", "fever", "headache", "fatigue", "loss of appetite"]

meningitis = ["stiff neck", "severe headache", "fever", "vomiting", "sensitivity to light"]

yellow_fever = ["fever", "headache", "muscle pain", "vomiting", "yellow eyes"]

dengue = ["high fever", "severe headache", "joint pain", "muscle pain", "skin rash"]

kidney_disease = ["swollen feet", "fatigue", "frequent urination", "nausea", "loss of appetite"]

urinary_tract_infection = ["painful urination", "frequent urination", "lower abdominal pain", "cloudy urine", "fever"]

peptic_ulcer = ["stomach pain", "bloating", "nausea", "heartburn", "vomiting"]

gastritis = ["stomach pain", "nausea", "vomiting", "bloating", "indigestion"]

appendicitis = ["lower right abdominal pain", "fever", "vomiting", "nausea", "loss of appetite"]

diarrhea = ["loose stool", "stomach cramps", "dehydration", "nausea", "fever"]

constipation = ["hard stool", "abdominal pain", "bloating", "straining", "infrequent bowel movements"]

gastroenteritis = ["diarrhea", "vomiting", "stomach cramps", "fever", "nausea"]

amoebiasis = ["bloody stool", "stomach pain", "diarrhea", "fever", "weight loss"]

schistosomiasis = ["blood in urine", "abdominal pain", "painful urination", "fever", "fatigue"]

hookworm = ["abdominal pain", "anemia", "fatigue", "diarrhea", "weight loss"]

ascariasis = ["abdominal pain", "nausea", "vomiting", "cough", "loss of appetite"]

ringworm = ["circular skin rash", "itching", "red patches", "scaly skin", "hair loss"]

scabies = ["intense itching", "skin rash", "small bumps", "skin irritation", "night itching"]

eczema = ["dry skin", "itching", "red patches", "skin inflammation", "cracked skin"]

acne = ["pimples", "blackheads", "whiteheads", "oily skin", "skin inflammation"]

dermatitis = ["skin redness", "itching", "swelling", "dry skin", "skin irritation"]

conjunctivitis = ["red eyes", "itchy eyes", "eye discharge", "watery eyes", "swollen eyelids"]

glaucoma = ["eye pain", "blurred vision", "headache", "red eyes", "vision loss"]

cataracts = ["blurred vision", "cloudy vision", "poor night vision", "light sensitivity", "faded colors"]

sinusitis = ["blocked nose", "facial pain", "headache", "runny nose", "reduced sense of smell"]

common_cold = ["sneezing", "runny nose", "sore throat", "cough", "nasal congestion"]

bronchitis = ["persistent cough", "chest discomfort", "mucus production", "wheezing", "fatigue"]

tonsillitis = ["sore throat", "difficulty swallowing", "fever", "swollen tonsils", "bad breath"]

ear_infection = ["ear pain", "hearing difficulty", "fever", "ear discharge", "irritability"]

anemia = ["fatigue", "pale skin", "dizziness", "shortness of breath", "weakness"]

sickle_cell_disease = ["severe body pain", "fatigue", "swelling of hands", "jaundice", "frequent infections"]

arthritis = ["joint pain", "joint stiffness", "swelling", "reduced movement", "joint tenderness"]

rheumatoid_arthritis = ["joint swelling", "joint pain", "morning stiffness", "fatigue", "joint tenderness"]

osteoporosis = ["back pain", "fractures", "loss of height", "poor posture", "bone pain"]

migraine = ["severe headache", "nausea", "vomiting", "light sensitivity", "blurred vision"]

epilepsy = ["seizures", "temporary confusion", "loss of awareness", "muscle jerking", "staring spells"]

stroke = ["face drooping", "arm weakness", "speech difficulty", "sudden confusion", "vision problems"]

depression = ["persistent sadness", "loss of interest", "fatigue", "sleep problems", "hopelessness"]

anxiety_disorder = ["excessive worry", "restlessness", "rapid heartbeat", "sweating", "difficulty sleeping"]

insomnia = ["difficulty sleeping", "daytime tiredness", "irritability", "poor concentration", "frequent waking"]

obesity = ["excess body weight", "breathlessness", "joint pain", "excessive sweating", "fatigue"]

malnutrition = ["weight loss", "weakness", "poor growth", "frequent infections", "fatigue"]

vitamin_d_deficiency = ["bone pain", "muscle weakness", "fatigue", "bone tenderness", "frequent infections"]

vitamin_b12_deficiency = ["fatigue", "numbness", "tingling hands", "memory problems", "weakness"]

goitre = ["neck swelling", "difficulty swallowing", "hoarse voice", "breathing difficulty", "throat discomfort"]

hyperthyroidism = ["weight loss", "rapid heartbeat", "excessive sweating", "trembling", "anxiety"]

hypothyroidism = ["weight gain", "fatigue", "cold sensitivity", "dry skin", "constipation"]

heart_failure = ["shortness of breath", "swollen legs", "fatigue", "persistent cough", "rapid heartbeat"]

coronary_artery_disease = ["chest pain", "shortness of breath", "fatigue", "dizziness", "nausea"]

stroke_recovery_complications = ["muscle weakness", "difficulty speaking", "poor balance", "swallowing difficulty", "memory problems"]

deep_vein_thrombosis = ["leg swelling", "leg pain", "warm skin", "skin redness", "leg tenderness"]

peptic_reflux = ["heartburn", "acid taste", "chest discomfort", "regurgitation", "difficulty swallowing"]

pancreatitis = ["upper abdominal pain", "back pain", "nausea", "vomiting", "fever"]

gallstones = ["upper abdominal pain", "nausea", "vomiting", "yellow eyes", "fever"]

liver_cirrhosis = ["abdominal swelling", "yellow skin", "fatigue", "easy bruising", "leg swelling"]

prostate_enlargement = ["frequent urination", "weak urine stream", "difficulty urinating", "night urination", "incomplete bladder emptying"]

prostatitis = ["pelvic pain", "painful urination", "frequent urination", "fever", "painful ejaculation"]

gonorrhea = ["painful urination", "genital discharge", "pelvic pain", "testicular pain", "abnormal vaginal discharge"]

syphilis = ["skin rash", "genital sores", "swollen lymph nodes", "fever", "fatigue"]

chlamydia = ["painful urination", "genital discharge", "pelvic pain", "testicular pain", "abnormal vaginal discharge"]

genital_herpes = ["genital blisters", "painful sores", "itching", "burning sensation", "swollen lymph nodes"]

hiv = ["fever", "night sweats", "weight loss", "swollen lymph nodes", "fatigue"]

pelvic_inflammatory_disease = ["lower abdominal pain", "fever", "abnormal discharge", "painful intercourse", "irregular bleeding"]

endometriosis = ["severe menstrual pain", "pelvic pain", "heavy periods", "painful intercourse", "infertility"]

fibroids = ["heavy menstrual bleeding", "pelvic pressure", "frequent urination", "back pain", "abdominal swelling"]

urinary_incontinence = ["urine leakage", "frequent urination", "sudden urge to urinate", "night urination", "difficulty controlling urination"]

piles = ["rectal bleeding", "anal itching", "pain during bowel movements", "swelling around anus", "discomfort"]

anal_fissure = ["pain during bowel movements", "rectal bleeding", "anal itching", "burning sensation", "anal spasm"]

hernia = ["abdominal bulge", "groin pain", "swelling", "discomfort when lifting", "pain when coughing"]

irritable_bowel_syndrome = ["abdominal cramps", "bloating", "diarrhea", "constipation", "excessive gas"]

lactose_intolerance = ["bloating", "diarrhea", "stomach cramps", "gas", "nausea"]

food_poisoning = ["vomiting", "diarrhea", "stomach cramps", "fever", "nausea"]

food_allergy = ["skin rash", "itching", "swelling", "vomiting", "difficulty breathing"]

heat_exhaustion = ["excessive sweating", "dizziness", "weakness", "headache", "nausea"]

dehydration = ["dry mouth", "dark urine", "dizziness", "excessive thirst", "fatigue"]

heat_stroke = ["high body temperature", "confusion", "hot skin", "rapid heartbeat", "headache"]

tetanus = ["muscle stiffness", "jaw tightness", "muscle spasms", "difficulty swallowing", "fever"]

rabies = ["fever", "difficulty swallowing", "excessive salivation", "agitation", "confusion"]

leprosy = ["skin patches", "numbness", "muscle weakness", "nerve damage", "skin lesions"]

onchocerciasis = ["severe itching", "skin lesions", "vision problems", "skin changes", "eye inflammation"]

lymphatic_filariasis = ["limb swelling", "fever", "pain", "swollen lymph nodes", "skin thickening"]

trachoma = ["eye irritation", "eye discharge", "eyelid swelling", "eye pain", "blurred vision"]

pertussis = ["severe coughing fits", "whooping cough", "vomiting after coughing", "runny nose", "fever"]

rubella = ["skin rash", "mild fever", "swollen lymph nodes", "joint pain", "headache"]

mumps = ["swollen cheeks", "jaw pain", "fever", "headache", "pain when chewing"]

polio = ["fever", "muscle weakness", "headache", "stiffness", "limb paralysis"]

rickets = ["bone pain", "bowed legs", "delayed growth", "muscle weakness", "skeletal deformities"]

scurvy = ["bleeding gums", "easy bruising", "joint pain", "fatigue", "poor wound healing"]

sus = input("Which illness do you suspect? ").lower().strip()

if sus == "malaria":
    symptoms = random.sample(malaria, 2)

elif sus == "typhoid":
    symptoms = random.sample(typhoid, 2)

elif sus == "cholera":
    symptoms = random.sample(cholera, 2)

elif sus == "tuberculosis":
    symptoms = random.sample(tuberculosis, 2)

elif sus == "pneumonia":
    symptoms = random.sample(pneumonia, 2)

elif sus == "diabetes":
    symptoms = random.sample(diabetes, 2)

elif sus == "hypertension":
    symptoms = random.sample(hypertension, 2)

elif sus == "asthma":
    symptoms = random.sample(asthma, 2)

elif sus == "influenza":
    symptoms = random.sample(influenza, 2)

elif sus == "covid_19":
    symptoms = random.sample(covid_19, 2)

elif sus == "hepatitis_b":
    symptoms = random.sample(hepatitis_b, 2)

elif sus == "hepatitis_c":
    symptoms = random.sample(hepatitis_c, 2)

elif sus == "measles":
    symptoms = random.sample(measles, 2)

elif sus == "chickenpox":
    symptoms = random.sample(chickenpox, 2)

elif sus == "meningitis":
    symptoms = random.sample(meningitis, 2)

elif sus == "yellow_fever":
    symptoms = random.sample(yellow_fever, 2)

elif sus == "dengue":
    symptoms = random.sample(dengue, 2)

elif sus == "kidney_disease":
    symptoms = random.sample(kidney_disease, 2)

elif sus == "urinary_tract_infection":
    symptoms = random.sample(urinary_tract_infection, 2)

elif sus == "peptic_ulcer":
    symptoms = random.sample(peptic_ulcer, 2)

elif sus == "gastritis":
    symptoms = random.sample(gastritis, 2)

elif sus == "appendicitis":
    symptoms = random.sample(appendicitis, 2)

elif sus == "diarrhea":
    symptoms = random.sample(diarrhea, 2)

elif sus == "constipation":
    symptoms = random.sample(constipation, 2)

elif sus == "gastroenteritis":
    symptoms = random.sample(gastroenteritis, 2)

elif sus == "amoebiasis":
    symptoms = random.sample(amoebiasis, 2)

elif sus == "schistosomiasis":
    symptoms = random.sample(schistosomiasis, 2)

elif sus == "hookworm":
    symptoms = random.sample(hookworm, 2)

elif sus == "ascariasis":
    symptoms = random.sample(ascariasis, 2)

elif sus == "ringworm":
    symptoms = random.sample(ringworm, 2)

elif sus == "scabies":
    symptoms = random.sample(scabies, 2)

elif sus == "eczema":
    symptoms = random.sample(eczema, 2)

elif sus == "acne":
    symptoms = random.sample(acne, 2)

elif sus == "dermatitis":
    symptoms = random.sample(dermatitis, 2)

elif sus == "conjunctivitis":
    symptoms = random.sample(conjunctivitis, 2)

elif sus == "glaucoma":
    symptoms = random.sample(glaucoma, 2)

elif sus == "cataracts":
    symptoms = random.sample(cataracts, 2)

elif sus == "sinusitis":
    symptoms = random.sample(sinusitis, 2)

elif sus == "common_cold":
    symptoms = random.sample(common_cold, 2)

elif sus == "bronchitis":
    symptoms = random.sample(bronchitis, 2)

elif sus == "tonsillitis":
    symptoms = random.sample(tonsillitis, 2)

elif sus == "ear_infection":
    symptoms = random.sample(ear_infection, 2)

elif sus == "anemia":
    symptoms = random.sample(anemia, 2)

elif sus == "sickle_cell_disease":
    symptoms = random.sample(sickle_cell_disease, 2)

elif sus == "arthritis":
    symptoms = random.sample(arthritis, 2)

elif sus == "rheumatoid_arthritis":
    symptoms = random.sample(rheumatoid_arthritis, 2)

elif sus == "osteoporosis":
    symptoms = random.sample(osteoporosis, 2)

elif sus == "migraine":
    symptoms = random.sample(migraine, 2)

elif sus == "epilepsy":
    symptoms = random.sample(epilepsy, 2)

elif sus == "stroke":
    symptoms = random.sample(stroke, 2)

elif sus == "depression":
    symptoms = random.sample(depression, 2)

elif sus == "anxiety_disorder":
    symptoms = random.sample(anxiety_disorder, 2)

elif sus == "insomnia":
    symptoms = random.sample(insomnia, 2)

elif sus == "obesity":
    symptoms = random.sample(obesity, 2)

elif sus == "malnutrition":
    symptoms = random.sample(malnutrition, 2)

elif sus == "vitamin_d_deficiency":
    symptoms = random.sample(vitamin_d_deficiency, 2)

elif sus == "vitamin_b12_deficiency":
    symptoms = random.sample(vitamin_b12_deficiency, 2)

elif sus == "goitre":
    symptoms = random.sample(goitre, 2)

elif sus == "hyperthyroidism":
    symptoms = random.sample(hyperthyroidism, 2)

elif sus == "hypothyroidism":
    symptoms = random.sample(hypothyroidism, 2)

elif sus == "heart_failure":
    symptoms = random.sample(heart_failure, 2)

elif sus == "coronary_artery_disease":
    symptoms = random.sample(coronary_artery_disease, 2)

elif sus == "stroke_recovery_complications":
    symptoms = random.sample(stroke_recovery_complications, 2)

elif sus == "deep_vein_thrombosis":
    symptoms = random.sample(deep_vein_thrombosis, 2)

elif sus == "peptic_reflux":
    symptoms = random.sample(peptic_reflux, 2)

elif sus == "pancreatitis":
    symptoms = random.sample(pancreatitis, 2)

elif sus == "gallstones":
    symptoms = random.sample(gallstones, 2)

elif sus == "liver_cirrhosis":
    symptoms = random.sample(liver_cirrhosis, 2)

elif sus == "prostate_enlargement":
    symptoms = random.sample(prostate_enlargement, 2)

elif sus == "prostatitis":
    symptoms = random.sample(prostatitis, 2)

elif sus == "gonorrhea":
    symptoms = random.sample(gonorrhea, 2)

elif sus == "syphilis":
    symptoms = random.sample(syphilis, 2)

elif sus == "chlamydia":
    symptoms = random.sample(chlamydia, 2)

elif sus == "genital_herpes":
    symptoms = random.sample(genital_herpes, 2)

elif sus == "hiv":
    symptoms = random.sample(hiv, 2)

elif sus == "pelvic_inflammatory_disease":
    symptoms = random.sample(pelvic_inflammatory_disease, 2)

elif sus == "endometriosis":
    symptoms = random.sample(endometriosis, 2)

elif sus == "fibroids":
    symptoms = random.sample(fibroids, 2)

elif sus == "urinary_incontinence":
    symptoms = random.sample(urinary_incontinence, 2)

elif sus == "piles":
    symptoms = random.sample(piles, 2)

elif sus == "anal_fissure":
    symptoms = random.sample(anal_fissure, 2)

elif sus == "hernia":
    symptoms = random.sample(hernia, 2)

elif sus == "irritable_bowel_syndrome":
    symptoms = random.sample(irritable_bowel_syndrome, 2)

elif sus == "lactose_intolerance":
    symptoms = random.sample(lactose_intolerance, 2)

elif sus == "food_poisoning":
    symptoms = random.sample(food_poisoning, 2)

elif sus == "food_allergy":
    symptoms = random.sample(food_allergy, 2)

elif sus == "heat_exhaustion":
    symptoms = random.sample(heat_exhaustion, 2)

elif sus == "dehydration":
    symptoms = random.sample(dehydration, 2)

elif sus == "heat_stroke":
    symptoms = random.sample(heat_stroke, 2)

elif sus == "tetanus":
    symptoms = random.sample(tetanus, 2)

elif sus == "rabies":
    symptoms = random.sample(rabies, 2)

elif sus == "leprosy":
    symptoms = random.sample(leprosy, 2)

elif sus == "onchocerciasis":
    symptoms = random.sample(onchocerciasis, 2)

elif sus == "lymphatic_filariasis":
    symptoms = random.sample(lymphatic_filariasis, 2)

elif sus == "trachoma":
    symptoms = random.sample(trachoma, 2)

elif sus == "pertussis":
    symptoms = random.sample(pertussis, 2)

elif sus == "rubella":
    symptoms = random.sample(rubella, 2)

elif sus == "mumps":
    symptoms = random.sample(mumps, 2)

elif sus == "polio":
    symptoms = random.sample(polio, 2)

elif sus == "rickets":
    symptoms = random.sample(rickets, 2)

elif sus == "scurvy":
    symptoms = random.sample(scurvy, 2)


else:
     print("Sorry, this illness is not available in the system.")
     exit()


patient = input("Enter your symptoms separated by commas:").lower().split()

matches = 0

for symptom in patient:
    
 if symptom.strip() in symptoms:
    matches += 1

 if matches >= 2:
    print(sus.capitalize(), "is a possible condition to investigate.")

 else:
    print("Symptoms do not sufficiently match", sus.capitalize())