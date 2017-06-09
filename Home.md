#!/usr/bin/env python
# -*- coding: utf-8 -*-
from __future__ import print_function
import time

import argparse
import sys
import librosa
from gtts import gTTS
#tts = gTTS(text='Hello', lang='en', slow=True)
#tts.save("hello.mp3")
input_file = "hello.mp3"
output_file = "stretched.mp3"
speed = 4
import os
import requests
#os.environ['NO_PROXY'] = 'stackoverflow.com'
#response = requests.get('http://www.stackoverflow.com')
#bashCommand = "cwm --rdf test.rdf --ntriples > test.nt"
noisefile = "./一二三四五.wav"
bashCommand1 = "ekho -o ./一二三四五.wav \"一二三四五六七八九十一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四五六七八九十一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四五六七八九十一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四五六七八九十一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四五六七八九十一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其一二三四物流其\""




def call_ekho(bashCommand):
  import subprocess
  process = subprocess.Popen(bashCommand.split(), stdout=subprocess.PIPE)
  output, error = process.communicate()

def stretch_demo(input_file, output_file, speed):
    '''Phase-vocoder time stretch demo function.

    :parameters:
      - input_file : str
          path to input audio
      - output_file : str
          path to save output (wav)
      - speed : float > 0
          speed up by this factor
    '''

    # 1. Load the wav file, resample
    print('Loading ', input_file)

    y, sr = librosa.load(input_file)

    # 2. Time-stretch through effects module
    print('Playing back at {:3.0f}% speed'.format(speed * 100))

    y_stretch = librosa.effects.time_stretch(y, speed)

    print('Saving stretched audio to: ', output_file)
    librosa.output.write_wav(output_file, y_stretch, sr)


def process_arguments(args):
    '''Argparse function to get the program parameters'''

    parser = argparse.ArgumentParser(description='Time stretching example')

    parser.add_argument('input_file',
                        action='store',
                        help='path to the input file (wav, mp3, etc)')

    parser.add_argument('output_file',
                        action='store',
                        help='path to the stretched output (wav)')

    parser.add_argument('-s', '--speed',
                        action='store',
                        type=float,
                        default=2.0,
                        required=False,
                        help='speed')

    return vars(parser.parse_args(args))

def addnoise(frontfile, noisefile, outfile, n_db):
  #n_db: the volume decrease
  from pydub import AudioSegment

  frontwav = AudioSegment.from_wav(frontfile)
  frontlen = frontwav.duration_seconds * 1000
  backwav = AudioSegment.from_wav(noisefile)
  backwav = backwav - n_db
  bakpart = backwav[:frontlen]
  combined = frontwav.overlay(backwav)

  combined.export(outfile, format='wav')



def BatchNoisy():
  import csv
  n_db = 5
  noisefile = "./一二三四五.wav"

  temp = ["" for x in range(4)]
  with open('input.csv', 'rb') as csvfile:
    print("open csv... ")
    spamreader = csv.reader(csvfile)
    for row in spamreader:
      for i in range(0,4):
        if row[i] == '':
          row[i] = temp[i]
        else:  temp[i] = row[i]
      filename = '-'.join(row)
      for p in plist:
        for s in slist:
          parastr = 'Para-s' + str(s) + '-p' + str(p)
          frontfile = "./wavdataM110/" + filename + parastr + ".wav"
          outfile = "./noisydataM110/" + filename + parastr + "DecDB" + str(n_db)+".wav"
          print([frontfile + noisefile])

          addnoise(frontfile, noisefile, outfile, n_db)
          time.sleep(5)




'''
-p, --pitch=PITCH_DELTA
        Set delta pitch. Value range from -100 to 100 (percent)
-a, --volume=VOLUME_DELTA
        Set delta volume. Value range from -100 to 100 (percent)
-s, --speed=SPEED
        Set delta speed. Value range from -50 to 300 (percent)

'''
plist = [-99, -80, -60, -40, -20, 0, 20, 40, 60, 80, 99]
slist = [-49, -25, -10, 0, 20, 50, 100, 150, 200, 299]

if __name__ == '__main__':
  call_ekho(bashCommand1)
  #generate noise wav

  BatchNoisy()
  if 0 :
    import csv
    temp = ["" for x in range(4)]
    with open('input.csv', 'rb') as csvfile:
      print("open csv... ")
      spamreader = csv.reader(csvfile)
      for row in spamreader:
        print(row)
        for i in range(0,4):
          if row[i] == '':
            row[i] = temp[i]
          else:  temp[i] = row[i]
        print(row)
        print('[' + ','.join(row) + ']')
        filename = '-'.join(row)
        for p in plist:
          for s in slist:
            parastr = 'Para-s' + str(s) + '-p' + str(p)
            bashCommandtemp = "ekho -o ./wavdataM110/" + filename + parastr + ".wav \""+row[4]+"\""
            print(bashCommandtemp)
            call_ekho(bashCommandtemp)
        #rint u'row[4]'.encode('utf-8')
        #['', '', '', '', '\xe5\x8f\x96\xe6\xb6\x88\xe6\x8e\xa5\xe6\x88\x91']

      #r2 = row[4]

    # get the parameters

    #parameters = process_arguments(sys.argv[1:])

    # Run the HPSS code
    #stretch_demo(parameters['input_file'],
    #            parameters['output_file'],
    #             parameters['speed'])
